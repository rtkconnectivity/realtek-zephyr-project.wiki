The manifest repository of Realtek Zephyr SDK is [realtek-zephyr-project](https://github.com/rtkconnectivity/realtek-zephyr-project), so the Versioning is based on this repo. Every Release, there would be a tag on this repo.

Realtek will tag each release on the [realtek-zephyr-project](https://github.com/rtkconnectivity/realtek-zephyr-project) with the following format: {upstream-tag}-rtk-MM.mm.pp

Example: `v4.4.0-rtk-01.01.00`

This tag can be broken down into 3 components:

### Components Breakdown

| Component | Description | Example |
|-----------|-------------|---------|
| **upstream-tag** | The full three-segment **release tag** of the upstream [Zephyr](https://github.com/zephyrproject-rtos/zephyr) repo that this Realtek release is based on. Pre-release tags (e.g. `-rc1`) and bare commits are not allowed. | `v4.4.0`, `v4.5.0` |
| **-rtk-** | Separator to identify this as a Realtek version | `-rtk-` |
| **MM** (Major) | Realtek major version, two digits, zero-padded. Bound to the upstream Zephyr **major.minor** version: it starts at `00` and increases by 1 each time Realtek moves to a new upstream major.minor. | `00`, `01`, `02` |
| **mm** (Minor) | Minor version of the Realtek changes, two digits, zero-padded | `01`, `02`, `03` |
| **pp** (Patch) | Patch version of the Realtek changes, two digits, zero-padded | `00`, `01`, `02` |

The upstream version is already visible in the prefix, so **MM.mm.pp only describes the changes made by Realtek**. A change of the upstream patch version (e.g. `v4.4.0` → `v4.4.1`) is expressed by the prefix and does not by itself bump MM or mm.

Current mapping between upstream version and Realtek major version:

| Upstream | MM | Branch |
|----------|----|--------|
| v3.7 | `00` | `rtk-v3.7-branch` |
| v4.4 | `01` | `rtk-v4.4-branch` |
| v4.5 (planned) | `02` | `rtk-v4.5-branch` |

> **Legacy tags:** Tags created before this rule, such as `v3.7-rtk-00.01.01`, use a two-segment upstream tag. They are kept as is, and any further release on the v3.7 line keeps the two-segment prefix (e.g., `v3.7-rtk-00.01.02`). For every other upstream version, tags must use the three-segment upstream tag.

## Versioning Rules

Realtek follows **Semantic Versioning** principles for the RTK version component (MM.mm.pp):

### **Major Version (MM)**

Increment **ONLY** when:
- ✅ Upstream Zephyr **major.minor** version is updated (e.g., v3.7 → v4.4, v4.4 → v4.5)

**Rules:**
- Major version increases by 1
- Minor version resets to `01` and Patch version resets to `00`
- This is the **ONLY** condition for Major version increment
- An upstream **patch** update (e.g., v4.4.0 → v4.4.1) does **NOT** increment the Major version

**Example:**
* v3.7-rtk-00.01.01   →  v4.4.0-rtk-01.01.00   (Upstream updated from v3.7 to v4.4)
* v4.4.1-rtk-01.03.02 →  v4.5.0-rtk-02.01.00   (Upstream updated from v4.4 to v4.5)


**Note:** Breaking changes or architectural changes within the same Zephyr upstream major.minor version will **NOT** increment the Major version. They should increment the Minor version instead.


### **Minor Version (mm)**

Increment when:
- ✅ New features are added (backward compatible)
- ✅ New hardware driver support is added
- ✅ Significant performance improvements
- ✅ New examples or tools are added
- ✅ Breaking changes (within the same upstream Zephyr major.minor version)
- ✅ Significant architectural changes
- ✅ Syncing an upstream patch release requires Realtek API or behavior changes

**Rules:**
- Minor version increases by 1
- Patch version resets to `00`

**Example:**
* v4.4.0-rtk-01.01.05  →  v4.4.0-rtk-01.02.00   (Added PM support)
* v4.4.0-rtk-01.02.00  →  v4.4.0-rtk-01.03.00   (Added Bluetooth LE Mesh)
* v4.4.0-rtk-01.03.00  →  v4.4.0-rtk-01.04.00   (Breaking API changes - but still on v4.4)


---

### **Patch Version (pp)**

Increment when:
- ✅ Bug fixes
- ✅ Security patches
- ✅ Documentation updates
- ✅ Minor code optimizations (no API changes)
- ✅ Syncing an upstream patch release (e.g., v4.4.0 → v4.4.1) without Realtek API or behavior changes

**Rules:**
- Patch version increases by 1

**Example:**
* v4.4.0-rtk-01.01.00  →  v4.4.0-rtk-01.01.01   (Fixed memory leak)
* v4.4.0-rtk-01.01.01  →  v4.4.0-rtk-01.01.02   (Fixed SPI driver bug)
* v4.4.0-rtk-01.01.02  →  v4.4.0-rtk-01.01.03   (Updated documentation)

---

### **Upstream Patch Update**

When Realtek syncs a new upstream patch release on the same major.minor line:

- The `upstream-tag` prefix changes to the new upstream tag.
- MM does not change, and **mm.pp does not reset**. The RTK counter keeps increasing on the same MM line, so `v4.4.0-rtk-01.02.01` and `v4.4.1-rtk-01.02.01` never both exist.
- Bump pp, or mm if the sync forces Realtek API or behavior changes (see the rules above).

**Example:**
* v4.4.0-rtk-01.02.01  →  v4.4.1-rtk-01.02.02   (Synced upstream v4.4.1, no API change)
* v4.4.1-rtk-01.02.02  →  v4.4.2-rtk-01.03.00   (Synced upstream v4.4.2, Realtek API adapted)

---

## Release Process

The [realtek-zephyr-project](https://github.com/rtkconnectivity/realtek-zephyr-project) manifest repo keeps one long-lived branch per upstream Zephyr major.minor version, named `rtk-v<major>.<minor>-branch` (e.g., `rtk-v3.7-branch`, `rtk-v4.4-branch`). Each branch is bound to one value of MM. Development and nightly tests run on that branch, whose `west.yml` tracks the branches of the projects it references (floating revisions, e.g., `realtek-main-v4.4` for `zephyr`).

To publish a release:

1. Pick the project revisions to release, preferably the combination that passed the latest nightly test (`west manifest --freeze`).
2. Create a commit on top of the branch that changes **only** `west.yml`, pinning `zephyr`, `hal_realtek` and `mcuboot` to those SHAs.
3. Create an **annotated tag** `{upstream-tag}-rtk-MM.mm.pp` on that commit, and push **only the tag**. The branch itself keeps its floating `west.yml`.
4. Optionally, in each pinned repo (`zephyr`, `hal_realtek`, `mcuboot`), create a tag with the same name on the pinned SHA for traceability. Tagging is not required as long as the pinned SHA stays on a protected branch (no force-push, no deletion).

Users can then reproduce a release with:

```
west init -m https://github.com/rtkconnectivity/realtek-zephyr-project --mr v4.4.0-rtk-01.02.01 ws
cd ws && west update
```

Notes:
- Release tags are created from **released upstream tags only**.
- A new `rtk-v<major>.<minor>-branch` is created only when moving to a new upstream major.minor version. Within the same major.minor, releases are tags on the existing branch.
- A separate maintenance branch for an old release is only created on demand, when a patch is needed for a previous mm line.
- Syncing a new upstream tag follows the [Zephyr Branch Rules](#zephyr-branch-rules) below.

---

## Zephyr Branch Rules

The `zephyr` repo carries Realtek commits on top of an upstream Zephyr release tag. Release manifests pin SHAs of this repo, so **a published SHA must never change or become unreachable**.

When updating to a new upstream tag (e.g., `v4.4.0` → `v4.4.1`):

1. Create a **new, clean branch** from the new upstream tag (e.g., `realtek-main-v4.4.1` from `v4.4.1`).
2. **Rebase** the Realtek commits from the old branch (e.g., `realtek-main-v4.4`) onto the new branch.
3. Update the `zephyr` revision in `west.yml` of the corresponding `rtk-v<major>.<minor>-branch` to the new branch.
4. Keep the old branch as it is. It stays frozen as the history of the previous upstream tag, and the SHAs pinned by earlier releases stay reachable on it.

**Not allowed:**
- ❌ Cherry-picking upstream fix commits onto the old branch to emulate the new upstream tag
- ❌ Rebasing the old branch onto the new upstream tag and force-pushing it

Both change the SHAs of commits that released manifests already pin. Zephyr branches must be protected against force-push and deletion.

The rebased Realtek commits get new SHAs on the new branch. This is expected, because the new branch is a different line. Released manifests still point at the old branch.
