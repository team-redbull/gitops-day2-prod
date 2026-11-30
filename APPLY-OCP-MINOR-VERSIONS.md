# APPLY-OCP-MINOR-VERSIONS — `ocp-versions/<x.y>/` next to `ocp-versions/<x.y.z>/`

Standalone apply guide for one change. Today the version layer is keyed by the
destination's **full patch** version only:

```
operators/<chart>/ocp-versions/4.16.27/{<chart>.yaml, values.yaml}     # read on 4.16.27 only
```

Many charts don't care about the z-stream: one pin holds for every 4.16.z. With
the current behaviour, every z-stream bump needs a new folder, and a forgotten
folder silently drops the pin. This change adds a **minor** slot, read
just below the exact one:

```
operators/<chart>/ocp-versions/4.16/{<chart>.yaml, values.yaml}        # NEW: every 4.16.z
operators/<chart>/ocp-versions/4.16.27/{<chart>.yaml, values.yaml}     # as today: exactly 4.16.27
```

For a destination on `4.16.27`, both stacks now read, lowest → highest:

```
operators/<chart>/<chart>.yaml | values.yaml          team default
operators/<chart>/ocp-versions/4.16/…                 NEW: the minor, if the folder exists
operators/<chart>/ocp-versions/4.16.27/…              the exact version, if the folder exists
… everything above it unchanged (sites/, defaults/, the cluster folder)
```

So:

| `4.16/` exists | `4.16.27/` exists | What the cluster on 4.16.27 gets |
|---|---|---|
| no | no | the team default, exactly as today |
| yes | no | `4.16/` |
| no | yes | `4.16.27/`, exactly as today |
| yes | yes | `4.16/`, then `4.16.27/` on top: **`4.16.27/` wins on every key it sets** |

**This is layering, not either/or.** The last row is a Helm merge, not a
file swap: a key set only in `4.16/` still applies when `4.16.27/` exists.
For `<chart>.yaml` that rarely matters, because an exact folder normally sets
`targetRevision` again, and that key then wins. For `values.yaml` it is
useful: the exact folder holds only the delta. To remove a minor-folder key
for one z-stream, set it to `null` in the exact folder. A real either/or is
not possible here: the platform chart that writes the `valueFiles` list cannot
see the sigs repo, so it cannot check which folders exist. It can only list
both, and `ignoreMissingValueFiles` skips any that are missing.

**What does not change:** how the version is resolved (day1 `mastertag`, or
a UPI cluster's own `version.yaml`), the `day2.gitops/ocp-version` label
(still the full `4.16.27`), the prod-hub (version-less, no slot), a UPI
cluster without `version.yaml` (version-less, no slot), app names, and the
generators. Two template files, one inserted block in each.

**This version is for the air-gap's platform**: `CHANGES.md` (A–E),
`APPLY-OCP-VERSIONS.md` and `APPLY-UPI.md` applied. `APPLY-DEFAULTS-ALL.md`
**may or may not** be applied, since the hunks do not touch its lines (§7.3
applied them to both states). `APPLY-EXCLUSIONS.md` (Phase F) is not applied
and there is no `tools/` directory. Every offline check below needs only
`git`, `helm` and `bash`.

> `<platform>` below is an `argocd-day2-platform` checkout, `<sigs>` a
> `sigs/<team>` checkout, `<team>` a sigs repo name, `<chart>` a chart folder
> name.

---

## 1. Before you start — checks to run in the air-gap

**Check 1 — the platform is in the state this guide patches.**

```bash
cd <platform>
git fetch && git checkout main && git pull
grep -cF 'ocp-versions/{{ $ocpVersion }}/'        operators/templates/operators.yaml  # -> 1  (APPLY-OCP-VERSIONS applied)
grep -cF 'ocp-versions/{{ .Values.ocpVersion }}/' deploy/templates/deployApp.yaml     # -> 1
grep -cF '{{- if $ocpVersion }}'                  operators/templates/operators.yaml  # -> 3  (APPLY-UPI applied: label, value, slot)
grep -cF '{{- if .Values.ocpVersion }}'           deploy/templates/deployApp.yaml     # -> 2  (label, slot)
grep -c  'ocpStream' operators/templates/operators.yaml deploy/templates/deployApp.yaml   # -> 0 and 0 (this guide not applied yet)
```

| Output | What it means | What to do |
|---|---|---|
| all as shown | the expected state | continue |
| the first two are `0`, or a `grep` finds `versions/ocp-` | the old `versions/ocp-<v>/` spelling is live | apply `APPLY-OCP-VERSIONS.md` first |
| the `if` counts are `0` | APPLY-UPI is not applied: the version slots have no guard | apply APPLY-UPI first. The §4 hunks anchor on that guard |
| `ocpStream` is not `0` | this guide, or part of it, is already applied | compare with §4 before going on |

**Check 2: per sigs repo, which version folders exist.** This is the only
part of the change that can alter what a cluster gets on the day it merges.
A folder named `x.y` is **never read today**. After the platform merge it is
read by every cluster on that minor. Run the §6.1 inventory in each of the
five sigs repos:

```bash
for r in <sigs-1> <sigs-2> <sigs-3> <sigs-4> <sigs-5>; do
  echo "== $r"; bash /tmp/minor-sigs-check.sh "$r"
done
```

Expected: `RESULT: nothing changes on merge` in every repo. A `LIVE` line is
an `x.y` folder that someone created earlier. It has been silently ignored
until now, and it takes effect when step b merges. Decide per folder: keep it,
because it is now what you want; delete it; or rename it to the exact version
it was meant for. Do this **before** step b (§3).

---

## 2. Why this is safe

**No generator changes.** `operators/` is never scanned by any generator
(the `directories:` paths are `sites/…`, `<clusterPath>/*`, `defaults/*/*`
only), so no Application can appear or disappear.

**Only the `valueFiles` list grows, and only by an optional slot.** Both new
slots are under `ignoreMissingValueFiles: true`, exactly like the exact-version
slot above them:

| What changes | How | Effect when no `x.y` folder exists |
|---|---|---|
| chart-level app `<team>-<cluster>-<chart>` on a **versioned** destination (MCE hub, hosted cluster, UPI with `version.yaml`) | `valueFiles` gains `ocp-versions/<x.y>/<chart>.yaml`, just above the `<x.y.z>` one | resolves to nothing: same deploy config |
| leaf `<team>-<cluster>-<chart>-deploy` on a versioned destination | `valueFiles` gains `ocp-versions/<x.y>/values.yaml`, just above the `<x.y.z>` one | resolves to nothing: same manifests, the leaf stays **Synced** |
| prod-hub apps, UPI clusters without `version.yaml`, discovery and wrapper apps | nothing | byte-identical |
| a destination whose tag is a bare `x.y` (only possible in a hand-written file: a UPI `version.yaml`, or an MCE's day1 `version.yaml`) | nothing: the minor slot would equal the exact slot, so it is skipped | byte-identical |

The leaf apps are manual-sync and their manifests don't change, so nothing
deploys. Mock result (§7.3): 37 → 37 apps, identity and resolved value
content unchanged, 24 apps with only a longer `valueFiles` list.

**The new slot can't be mistaken for another minor.** The minor is cut from
the full version with an anchored regex (`^[0-9]+\.[0-9]+`), so `4.9.3` reads
`4.9/` and `4.19.1` reads `4.19/`. A cluster on 4.19 never reads `4.1/` or
`4.9/`.

**When an `x.y` folder already exists** (§1 check 2 printed `LIVE`), the
chart-level apps auto-sync the new leaf spec. If the folder has a
`<chart>.yaml`, the leaf's `targetRevision` or other deploy config changes on
its own. The leaf is manual-sync, unless that folder's or a higher layer's
`syncPolicy` says otherwise, so it shows OutOfSync and deploys nothing until
someone syncs it. That is why check 2 comes first.

---

## 3. Order of work and gates

| Step | What | Gate before the next step |
|---|---|---|
| a | §1, both checks; resolve every `LIVE` folder | all green |
| b | §4 platform patch, one MR in `<platform>` | **before merge**: §5 prints `RESULT: PASS` and the §9 greps match. **after merge**: §7.1 |
| c | the first `x.y` folder in a sigs repo (§6.2) | **before merge**: §6.1 lists it as `LIVE` and you meant it. **after merge**: §7.2 |

Order between platform and sigs: step b first. An `x.y` folder merged before
step b is read by nothing until step b lands, which is the hazard check 2
exists for. It is not a broken state.

**Rollback.** Revert the step b MR. The `x.y` slots disappear from every
`valueFiles` list, and any `x.y` folder becomes dead again. A destination that
was getting a pin from an `x.y` folder falls back to its exact `x.y.z` folder
if it has one, and otherwise to the team default. Before reverting, copy those
pins into the exact folders you need, as was required before this change.

---

## 4. Platform repo — `argocd-day2-platform`

Two edited files, no new ones. Each block is a unified diff with paths
relative to the platform repo root. The hunks anchor on four lines that are
identical with and without APPLY-DEFAULTS-ALL: the team-default slot, the
`if` guard from APPLY-UPI, the exact-version slot, and its `end`. **No GitLab
host appears in them**, so there is nothing to substitute.

Save each block to a file in `<platform>`, then check and apply:

```bash
cd <platform>
git apply --check minor-*.patch && git apply minor-*.patch
rm minor-*.patch
```

Line offsets are expected (`Hunk #1 succeeded at 179 (offset -8 lines)` or
similar), because the air-gap's files differ in length from the mock's. If
`git apply --check` **rejects** a hunk, §1 check 1 tells you which guide is
missing. Each hunk only inserts lines, so you can apply it by hand and let §5
confirm.

### 4.1 `operators/templates/operators.yaml` — the deploy-config stack

Save as `minor-operators.patch`:

```diff
--- a/operators/templates/operators.yaml
+++ b/operators/templates/operators.yaml
@@ -187,4 +187,8 @@ spec:
               - '$values/operators/{{ "{{" }}path.basename{{ "}}" }}/{{ "{{" }}path.basename{{ "}}" }}.yaml'
               {{- if $ocpVersion }}
+              {{- $ocpStream := regexFind "^[0-9]+\\.[0-9]+" $ocpVersion }}
+              {{- if and $ocpStream (ne $ocpStream $ocpVersion) }}
+              - '$values/operators/{{ "{{" }}path.basename{{ "}}" }}/ocp-versions/{{ $ocpStream }}/{{ "{{" }}path.basename{{ "}}" }}.yaml'
+              {{- end }}
               - '$values/operators/{{ "{{" }}path.basename{{ "}}" }}/ocp-versions/{{ $ocpVersion }}/{{ "{{" }}path.basename{{ "}}" }}.yaml'
               {{- end }}
```

What the four lines do:

- `regexFind "^[0-9]+\\.[0-9]+"`: `4.16.27` → `4.16`. Inside a Helm
  double-quoted string, `\\.` is a literal dot. Write it exactly like this:
  a single `\.` is a template parse error.
- `ne $ocpStream $ocpVersion`: skips the slot when the tag is a bare `4.16`,
  so one folder is never listed twice.
- `and $ocpStream`: skips the slot when the tag does not start with digits,
  so `ocp-versions//` is never emitted.
- The whole block sits **inside** `{{- if $ocpVersion }}`, so version-less
  destinations (a UPI cluster without `version.yaml`) are untouched.
  `$ocpVersion` is already derived at the top of the file. Nothing else reads
  `$ocpStream`.

### 4.2 `deploy/templates/deployApp.yaml` — the workload-values stack

Save as `minor-deploy.patch`:

```diff
--- a/deploy/templates/deployApp.yaml
+++ b/deploy/templates/deployApp.yaml
@@ -76,4 +76,8 @@ spec:
           - '$values/operators/{{ .Values.operator }}/values.yaml'
           {{- if .Values.ocpVersion }}
+          {{- $ocpStream := regexFind "^[0-9]+\\.[0-9]+" (toString .Values.ocpVersion) }}
+          {{- if and $ocpStream (ne $ocpStream (toString .Values.ocpVersion)) }}
+          - '$values/operators/{{ .Values.operator }}/ocp-versions/{{ $ocpStream }}/values.yaml'
+          {{- end }}
           - '$values/operators/{{ .Values.operator }}/ocp-versions/{{ .Values.ocpVersion }}/values.yaml'
           {{- end }}
```

The same rule as in 4.1, applied to the `ocpVersion` value that the
operators chart passes down. The minor is derived here from that value and is
not passed as a new value, so the chart-level apps' `helm.values` don't
change. The block is in the fleet branch only: the hub branch above it has no
version slot, and still has none.

### 4.3 `operators/templates/operators.yaml` — the preamble comment (optional)

Comment only. Argo never sees it and §5 ignores it, but the current text
("EVERY upgrade — z-streams included — needs its folder") stops being true.
Save as `minor-comment.patch`. If its context does not match your preamble,
edit the comment by hand or skip the file:

```diff
--- a/operators/templates/operators.yaml
+++ b/operators/templates/operators.yaml
@@ -8,8 +8,12 @@
                            (upiAppset; day1 does not know UPI clusters)
      One derivation either way: strip the arch at the first '-' and use the
-     rest verbatim (4.16.27-x86_64 -> 4.16.27). Version-pin layers are keyed
-     by that exact version, so EVERY upgrade — z-streams included — needs its
-     operators/<chart>/ocp-versions/<v>/ folder created BEFORE day1 flips the
-     tag, or a pinned chart silently falls back to the team default.
+     rest verbatim (4.16.27-x86_64 -> 4.16.27). Version-pin layers come in
+     two widths, both optional, the patch one on top:
+       operators/<chart>/ocp-versions/<x.y>/    every z-stream of the minor (4.16)
+       operators/<chart>/ocp-versions/<x.y.z>/  that exact version   (4.16.27)
+     A layer must exist BEFORE day1 flips the tag, or a pinned chart silently
+     falls back to the team default; a minor-wide folder covers z-stream flips.
+     The <x.y> slot is skipped when it would equal <v> (a bare 4.16 tag), so
+     the same folder is never listed twice.
      Only a UPI cluster may lack a tag: it is then version-less like prod-hub,
      $ocpVersion is "" and every version-dependent line below is skipped.
```

### 4.4 Untouched

`mces/`, `clusters/`, `groups/`, `upis/` and every other template. No
generator, label, name, namespace or sync policy changes.

---

## 5. Offline render check — `helm` only

The offline gate for step b. It renders `operators` and `deploy` with
`helm template` twice: once from `origin/main` and once from your working
tree. For each render it builds the **expected** output: the `origin/main`
render with one line inserted directly above the `ocp-versions/<x.y.z>/`
line, which is the same line with `<x.y>` in its place. Where no slot is
expected (bare `x.y` tag, no version, prod-hub), the expected output is the
`origin/main` render unchanged. The branch render must equal the expected
output **byte for byte**. So the check proves three things: the slot is
there, it is above the exact one, and nothing else changed.

The values are placeholders: which keys are set picks the template branch,
and the names don't matter. YAML comment lines are ignored, as Argo ignores
them. Both sides get the same minimal `Chart.yaml`.

Save the script outside the repo, for example as
`/tmp/minor-render-check.sh`, and run it from `<platform>` with the §4
changes in the working tree:

```bash
cd <platform>
git fetch
bash /tmp/minor-render-check.sh               # compares against origin/main
```

If this change is already merged, pass the last commit before it as `$1`.

```bash
#!/usr/bin/env bash
# ocp-versions/<x.y> platform MR, offline gate. Run from <platform> with the §4
# changes in the working tree. Needs git and helm only.
# Compares against origin/main, or the ref given as $1.
set -u
BASE_REF=${1:-origin/main}
TMP=$(mktemp -d); OLD=$TMP/old; NEW=$TMP/new; mkdir -p "$OLD" "$NEW"
git archive "$BASE_REF" operators deploy | tar -x -C "$OLD" || { echo "cannot read $BASE_REF"; exit 2; }
grep -q 'ocp-versions/{{ \$ocpVersion }}/' "$OLD/operators/templates/operators.yaml" \
  || { echo "$BASE_REF has no ocp-versions/<v>/ slot: apply APPLY-OCP-VERSIONS.md first"; exit 2; }
grep -q 'ocpStream' "$OLD/operators/templates/operators.yaml" "$OLD/deploy/templates/deployApp.yaml" \
  && { echo "$BASE_REF already has this change: pass the commit before it as \$1"; exit 2; }
cp -R operators deploy "$NEW"/
# Same minimal Chart.yaml on both sides: the render must not depend on it.
for d in "$OLD" "$NEW"; do for c in operators deploy; do
  printf 'apiVersion: v2\nname: %s\nversion: 0.1.0\n' $c > "$d/$c/Chart.yaml"
done; done
rc=0

# Placeholder values. Only which keys are set matters: that picks the branch.
M='group: t
env: prod
site: s1
mce: m1
mcePath: sites/s1/prod/mces/m1'
U='group: t
env: prod
site: s1
cluster: u1
clusterPath: sites/s1/prod/upi/u1
upiPath: sites/s1/prod/upi
upi: true
argoNamespace: openshift-gitops-upi'
MCE="$M
cluster: in-cluster
clusterPath: sites/s1/prod/mces/m1/in-cluster"
HC="$M
cluster: hc1
clusterPath: sites/s1/prod/mces/m1/hc1"
vf() { printf '%s\n' "$@" > "$TMP/v$((++n))"; echo "$TMP/v$n"; }; n=0

render() { # dir chart valuesfile -> stdout; a failed render prints RENDER-FAILED
  # YAML comment lines are dropped (Argo never sees them); "# Source:" is kept.
  { helm template x "$1/$2" -f "$3" 2>&1 || echo "RENDER-FAILED"; } |
    awk '!/^[[:space:]]*#/ || /^# Source:/'
}

check() { # label chart valuesfile [x.y.z x.y]: expected = base render, plus
          # the x.y slot inserted right above the x.y.z slot. No x.y: no change.
  local label=$1 chart=$2 f=$3 full=${4:-} stream=${5:-}
  render "$OLD" "$chart" "$f" > $TMP/o; render "$NEW" "$chart" "$f" > $TMP/n
  if [ -n "$stream" ]; then
    awk -v full="/ocp-versions/$full/" -v stream="/ocp-versions/$stream/" '
      !done && index($0, full) { l = $0; sub(full, stream, l); print l; done = 1 }
      { print }
      END { if (!done) print "ANCHOR-NOT-FOUND: " full }' $TMP/o > $TMP/e
  else cp $TMP/o $TMP/e; fi
  if grep -q RENDER-FAILED $TMP/o $TMP/n; then
    echo "  FAIL  $chart, $label: render error"; grep -h "^Error" $TMP/o $TMP/n | head -3 | sed 's/^/        /'; rc=1
  elif grep -q ANCHOR-NOT-FOUND $TMP/e; then
    echo "  FAIL  $chart, $label: $BASE_REF has no ocp-versions/$full/ slot"; rc=1
  elif diff $TMP/e $TMP/n > $TMP/d; then
    if [ -n "$stream" ]; then echo "  ok    $chart, $label: + ocp-versions/$stream/ above ocp-versions/$full/"
    else echo "  ok    $chart, $label: unchanged"; fi
  else
    echo "  FAIL  $chart, $label: differs from $BASE_REF + §4 (< expected, > got):"; sed 's/^/        /' $TMP/d; rc=1
  fi
}

echo "operators: the <chart>.yaml pin stack"
check "MCE hub, 4.16.27-x86_64"  operators "$(vf "$MCE" 'mastertag: 4.16.27-x86_64')" 4.16.27 4.16
check "hosted, 4.16.27-x86_64"   operators "$(vf "$HC"  'mastertag: 4.16.27-x86_64')" 4.16.27 4.16
check "hosted, 4.9.3 (one digit)" operators "$(vf "$HC" 'mastertag: 4.9.3-x86_64')"   4.9.3   4.9
check "hosted, 4.19.1"           operators "$(vf "$HC"  'mastertag: 4.19.1')"         4.19.1  4.19
check "UPI, 4.16.27"             operators "$(vf "$U"   'mastertag: 4.16.27')"        4.16.27 4.16
check "UPI, bare 4.16"           operators "$(vf "$U"   'mastertag: "4.16"')"
check "UPI, no version"          operators "$(vf "$U")"
echo "deploy: the values.yaml workload stack"
check "MCE hub, 4.16.27"         deploy "$(vf "$MCE" "ocpVersion: '4.16.27'" 'operator: c1')" 4.16.27 4.16
check "hosted, 4.16.27"          deploy "$(vf "$HC"  "ocpVersion: '4.16.27'" 'operator: c1')" 4.16.27 4.16
check "hosted, 4.9.3"            deploy "$(vf "$HC"  "ocpVersion: '4.9.3'"   'operator: c1')" 4.9.3   4.9
check "UPI, 4.16.27"             deploy "$(vf "$U"   "ocpVersion: '4.16.27'" 'operator: c1')" 4.16.27 4.16
check "UPI, bare 4.16"           deploy "$(vf "$U"   "ocpVersion: '4.16'"    'operator: c1')"
check "UPI, no version"          deploy "$(vf "$U"   'operator: c1')"
check "prod-hub"                 deploy "$(vf 'group: t' 'cluster: in-cluster' 'hub: true' 'operator: c1')"

rm -rf "$TMP"
echo; [ $rc -eq 0 ] && echo "RESULT: PASS" || echo "RESULT: FAIL"
exit $rc
```

Expected output:

```
operators: the <chart>.yaml pin stack
  ok    operators, MCE hub, 4.16.27-x86_64: + ocp-versions/4.16/ above ocp-versions/4.16.27/
  ok    operators, hosted, 4.16.27-x86_64: + ocp-versions/4.16/ above ocp-versions/4.16.27/
  ok    operators, hosted, 4.9.3 (one digit): + ocp-versions/4.9/ above ocp-versions/4.9.3/
  ok    operators, hosted, 4.19.1: + ocp-versions/4.19/ above ocp-versions/4.19.1/
  ok    operators, UPI, 4.16.27: + ocp-versions/4.16/ above ocp-versions/4.16.27/
  ok    operators, UPI, bare 4.16: unchanged
  ok    operators, UPI, no version: unchanged
deploy: the values.yaml workload stack
  ok    deploy, MCE hub, 4.16.27: + ocp-versions/4.16/ above ocp-versions/4.16.27/
  ok    deploy, hosted, 4.16.27: + ocp-versions/4.16/ above ocp-versions/4.16.27/
  ok    deploy, hosted, 4.9.3: + ocp-versions/4.9/ above ocp-versions/4.9.3/
  ok    deploy, UPI, 4.16.27: + ocp-versions/4.16/ above ocp-versions/4.16.27/
  ok    deploy, UPI, bare 4.16: unchanged
  ok    deploy, UPI, no version: unchanged
  ok    deploy, prod-hub: unchanged

RESULT: PASS
```

Any `FAIL` stops the MR. The diff it prints is `<` expected, `>` got:

- **`render error`**: usually the regex escape. It must be `\\.` inside the
  double quotes; a single `\.` gives `parse error ... invalid syntax`. An
  unescaped `.` renders the same paths for real tags and passes here. §9's
  `regexFind` grep is what catches it.
- **`has no ocp-versions/<x.y.z>/ slot`**: the base is not the §1 state.
  Check `$1`.
- **`differs ...` with the `<x.y>` line below the `<x.y.z>` line**: the
  block was inserted after the exact slot instead of before it. The exact
  version would then lose to the minor.
- **`differs ...` on the `bare 4.16` cases**: the `ne` guard is missing, so
  one folder is listed twice.
- **`differs ...` on `operators` or `deploy` only**: one of the two hunks was
  not applied.
- **`differs ...` in a line §4 does not touch**: an unrelated edit in the MR.
  Take it out, or move it to its own MR.

What the check can't see: which folders exist in the sigs repos. That is
§6.1.

---

## 6. Sigs repos

### 6.1 The inventory: which version folders are read

Save as `/tmp/minor-sigs-check.sh`. It reads git rather than the working
tree, so run it on a clean checkout of the branch you are about to merge:

```bash
#!/usr/bin/env bash
# ocp-versions/<x.y>, sigs repo inventory. Run from a sigs/<team> checkout (or
# pass its path as $1). Needs git and bash only. Reads git, not the work tree.
# Exit 0 = nothing goes live on the platform merge; 1 = review the LIVE lines.
cd "${1:-.}" || exit 2
rc=0; n=0
while IFS= read -r d; do
  n=$((n+1)); v=${d##*/}
  if   [[ $v =~ ^[0-9]+\.[0-9]+$ ]];         then echo "  LIVE    $d/   x.y: read from the platform merge on"; rc=1
  elif [[ $v =~ ^[0-9]+\.[0-9]+\.[0-9]+$ ]]; then echo "  ok      $d/   x.y.z: read today, read after"
  else                                            echo "  DEAD    $d/   not x.y or x.y.z: never read, before or after"
  fi
done < <(git ls-files -- 'operators/*/ocp-versions/*/*' | cut -d/ -f1-4 | sort -u)
echo; echo "$n version folder(s)"
[ $rc -eq 0 ] && echo "RESULT: nothing changes on merge" || echo "RESULT: REVIEW the LIVE folders before the platform merge"
exit $rc
```

Example, on a repo with one of each:

```
  LIVE    operators/a/ocp-versions/4.16/   x.y: read from the platform merge on
  ok      operators/a/ocp-versions/4.16.27/   x.y.z: read today, read after
  DEAD    operators/b/ocp-versions/v4.16/   not x.y or x.y.z: never read, before or after

3 version folder(s)
RESULT: REVIEW the LIVE folders before the platform merge
```

- **Before step b**, every `LIVE` line is a decision (§1 check 2).
- **After step b**, `LIVE` is the normal state of a minor folder. Run the
  script in a sigs MR to see what the repo pins, and treat `DEAD` as the
  error: `4.16.x`, `v4.16`, `4` or `4.16.27-x86_64` are never read.

### 6.2 Using a minor folder

```
operators/<chart>/
├── <chart>.yaml                  # team default
├── values.yaml
└── ocp-versions/
    ├── 4.16/                     # every 4.16.z destination
    │   ├── <chart>.yaml          #   e.g. targetRevision: "2.1.4"
    │   └── values.yaml
    └── 4.16.27/                  # optional: only what differs on exactly 4.16.27
        └── values.yaml           #   overrides 4.16/values.yaml key by key
```

Rules for the teams:

1. **Prefer the minor folder.** A pin that holds for the whole minor goes in
   `ocp-versions/<x.y>/`. A z-stream bump then needs no new folder, and a
   forgotten folder can no longer drop the pin.
2. **The exact folder only for what is specific to one z-stream.** It is
   layered on top of the minor folder, so write only the keys that differ.
   To remove a minor-folder key for that version, set it to `null`.
3. **Name the folder exactly `x.y` or `x.y.z`**: digits and dots, no `v`, no
   `x`, no arch suffix. Anything else is silently never read (§6.1 `DEAD`).
4. **Unchanged: a minor upgrade needs the new folder before day1 flips the
   tag.** `4.16 → 4.17` moves every destination off `ocp-versions/4.16/`,
   and if `ocp-versions/4.17/` does not exist for a pinned chart, it falls
   back to the team default.
5. **Keep hand-written tags full.** A UPI `version.yaml` and an MCE's day1
   `version.yaml` are hand-maintained, and should carry the full version as
   today. If a bare minor is ever written there, quote it:
   `mastertag: "4.16"`. Unquoted, YAML reads `4.10` as the number 4.1. A
   bare minor reads `ocp-versions/4.16/` once.

### 6.3 What the teams need to be told

> Version pins can now live in `operators/<chart>/ocp-versions/<x.y>/`
> (`4.16`), read by every 4.16.z cluster. `ocp-versions/<x.y.z>/` (`4.16.27`)
> still works and is layered on top: it wins on every key it sets. Put
> minor-wide pins in the `x.y` folder and z-stream bumps need nothing. Still
> create the new `x.y` folder before a minor upgrade.

---

## 7. Verify

### 7.1 After the platform MR (step b)

**Before merging:** §5 prints `RESULT: PASS`, the §9 greps match, and §1
check 2 found no `LIVE` folder you haven't decided on. Record every app's sync
status on each Argo (every MCE, B; prod-hub A does not change), to compare
after the merge:

```bash
oc get applications -A --no-headers \
  -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status \
  | sort > /tmp/apps-before-<argo>.txt
```

**After merging**, once the chart-level apps have reconciled (a few minutes):

```bash
# one leaf on a 4.16.27 destination: the minor slot sits right above the exact one
oc get application <team>-<cluster>-<chart>-deploy -n gitops-<team> \
  -o jsonpath='{range .spec.sources[0].helm.valueFiles[*]}{@}{"\n"}{end}' | grep ocp-versions
# -> $values/operators/<chart>/ocp-versions/4.16/values.yaml
#    $values/operators/<chart>/ocp-versions/4.16.27/values.yaml

# its chart-level app: the same for <chart>.yaml
oc get application <team>-<cluster>-<chart> -n gitops-<team> \
  -o jsonpath='{range .spec.sources[0].helm.valueFiles[*]}{@}{"\n"}{end}' | grep ocp-versions

# on every Argo: same apps, same sync and health as before
oc get applications -A --no-headers \
  -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status \
  | sort | diff /tmp/apps-before-<argo>.txt -                    # -> no output
```

On B, the namespace is `openshift-gitops-upi`. A leaf that changed sync status
means an `x.y` folder is now read. That is expected only for the folders you
kept in §1 check 2. `argocd app diff` on the leaf shows what it would change.

### 7.2 After the first minor folder (step c)

Every leaf of that chart on a destination of that minor goes OutOfSync if the
folder changes its manifests. It deploys nothing (manual sync). Leaves on
other minors don't change:

```bash
oc get applications -A -l day2.gitops/chart=<chart> \
  -o custom-columns=NAME:.metadata.name,VER:.metadata.labels.day2\\.gitops/ocp-version,SYNC:.status.sync.status
```

Sync one destination first, check it, then the rest:

```bash
argocd app sync -l day2.gitops/chart=<chart>,day2.gitops/cluster=<cluster>
```

### 7.3 Verification in the mock

The mock's platform carries Phase F and APPLY-DEFAULTS-ALL. The change was
made there and checked with the mock's render harness. The §4 patch files,
extracted from this document, were then applied with `git apply` to two
copies of the platform: one with APPLY-DEFAULTS-ALL, one without (the last
commit before it). Both copies carry Phase F. **The patches were not applied
to a no-F file.** The no-F `operators.yaml` and `deployApp.yaml` hunks in
`APPLY-UPI.md` §4.3/§4.4, and its preamble, show the same context lines
contiguous. Phase F's lines are elsewhere in the file. Probes were removed
after each run.

| Step / probe | Result |
|---|---|
| step b, harness | 37 → 37 apps, `IDENTITY OK` (names, destinations, releaseNames, syncPolicies, resolved value-file **contents** unchanged). 24 INFO `valueFiles list changed`: the chart-level and leaf apps on versioned destinations. The prod-hub leaf has no slot |
| §4 patches, with and without APPLY-DEFAULTS-ALL | `git apply --check` clean on both (line offsets only). With the change applied, the result is byte-identical to the verified mock templates |
| `ocp-versions/4.16/` only (`<chart>.yaml` + `values.yaml`) | read by the 6 `cluster-roles` apps on the three 4.16.27 destinations (2 hosted, 1 UPI with `version.yaml`); not by the two 4.20.9 hosted clusters. Harness exit 0, no check failures |
| `4.16/` and `4.16.27/` both | each leaf resolves `4.16/values.yaml`, then `4.16.27/values.yaml`, in that order |
| `ocp-versions/4.20/` only | read by the 4.20.9 clusters only; not by the 4.16.27 ones. Harness exit 0, no check failures |
| `helm template`, tags `4.16.27-x86_64`, `4.16.27`, `4.16`, `4.9.3`, `4.19.1`, `weird`, none | `4.16`+`4.16.27`; `4.16`+`4.16.27`; `4.16` once; `4.9`+`4.9.3`; `4.19`+`4.19.1`; `weird` only; no slot |
| §5 | `RESULT: PASS` on both copies. Six planted mistakes each make it `FAIL`: minor slot below the exact one, deploy hunk skipped, `ne` guard removed, an unrelated `selfHeal` edit, minor slot pointing at the full version, a single `\.` in the regex. An unescaped `.` passes §5 and fails §9 |
| §6.1 | `0 version folder(s)` on the mock; `LIVE` / `ok` / `DEAD` correctly classified on a planted repo (`4.16`, `4.20`, `4.16.27`, `v4.16`) |

---

## 8. Docs

The mock updated these alongside the templates. Carry them over if you keep
copies in the air-gap:

| File | Change |
|---|---|
| `argocd-day2-platform/README.md` | stack tables row 2 (`<x.y>` then `<x.y.z>`), footgun §8.3-2, the pin example, glossary |
| `ARCHITECTURE.md` | stack tables row 2, §4.1 (what `ocpVersion` selects), §4.2 pin levels, §4.3 escalation, footgun §4.4-2, the upgrade runbook step, the invariants checklist, glossary |
| `sigs/<team>/README.md` | the pin-scope table, the version-key paragraph, the create-before-flip warning |

The `defaults/*/README.md` value-stack lists still say
`operators/<chart>/ocp-versions/<v>/`. This is still correct as the name of
the layer, so they were left alone. `REFACTOR-PLAN.md` and `CHANGES.md` are
the record of earlier decisions and are not updated.

---

## 9. Final gate

```bash
cd <platform>
grep -c 'ocpStream' operators/templates/operators.yaml deploy/templates/deployApp.yaml
                                            # -> 3 and 3 (derive, guard, slot)
grep -cF 'regexFind "^[0-9]+\\.[0-9]+"' operators/templates/operators.yaml deploy/templates/deployApp.yaml
                                            # -> 1 and 1 (escape exactly as in §4)
grep -B1 -F 'ocp-versions/{{ $ocpVersion }}/' operators/templates/operators.yaml | head -1
                                            # -> {{- end }}     (the minor block sits directly above)
grep -B1 -F 'ocp-versions/{{ .Values.ocpVersion }}/' deploy/templates/deployApp.yaml | head -1
                                            # -> {{- end }}
git diff --stat origin/main                 # -> 2 files: operators.yaml, deployApp.yaml
```

Then §5 (`RESULT: PASS`), §6.1 in every sigs repo, and §7.1 after the merge.
