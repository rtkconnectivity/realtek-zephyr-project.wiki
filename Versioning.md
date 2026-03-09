The manifest repository of Realtek Zephyr SDK is [realtek-zephyr-project](https://github.com/rtkconnectivity/realtek-zephyr-project), so the Versioning is based on this repo. Every Release, there would be a tag on this repo.

Realtek will tag each release on the [realtek-zephyr-project](https://github.com/rtkconnectivity/realtek-zephyr-project) with the following format: {upstream-tag}-rtk-MM.mm.pp

This tag can be broken down into 3 components:

### Components Breakdown

| Component | Description | Example |
|-----------|-------------|---------|
| **upstream-tag** | The tag or commit of the upstream [Zephyr](https://github.com/zephyrproject-rtos/zephyr) repo that this Realtek release is based on | `v3.7`, `v4.3` |
| **-rtk-** | Separator to identify this as a Realtek version | `-rtk-` |
| **X** (Major) | Major version number | `1`, `2`, `3` |
| **Y** (Minor) | Minor version number | `0`, `1`, `2` |
| **Z** (Patch) | Patch version number | `0`, `1`, `2` |

## Versioning Rules

Realtek follows **Semantic Versioning** principles for the RTK version component (X.Y.Z):

### **Major Version (X)**

Increment **ONLY** when:
- ✅ Upstream Zephyr version is updated (e.g., v3.7 → v4.3)

**Rules:**
- Major version increases by 1
- Minor and Patch versions reset to 0
- This is the **ONLY** condition for Major version increment

**Example:**
* v3.7-rtk-1.5.3  →  v4.3-rtk-2.0.0   (Upstream updated from v3.7 to v4.3)
* v4.3-rtk-2.8.15 →  v4.5-rtk-3.0.0   (Upstream updated from v4.3 to v4.5)


**Note:** Breaking changes or architectural changes within the same Zephyr upstream version will **NOT** increment the Major version. They should increment the Minor version instead.


### **Minor Version (Y)**

Increment when:
- ✅ New features are added (backward compatible)
- ✅ New hardware driver support is added
- ✅ Significant performance improvements
- ✅ New examples or tools are added
- ✅ Breaking changes (within the same upstream Zephyr version)
- ✅ Significant architectural changes

**Rules:**
- Minor version increases by 1
- Patch version resets to 0

**Example:**
* v3.7-rtk-1.0.5  →  v3.7-rtk-1.1.0   (Added PM support)
* v3.7-rtk-1.1.0  →  v3.7-rtk-1.2.0   (Added Bluetooth LE Mesh)
* v3.7-rtk-1.2.0  →  v3.7-rtk-1.3.0   (Breaking API changes - but still on v3.7)


---

### **Patch Version (Z)**

Increment when:
- ✅ Bug fixes
- ✅ Security patches
- ✅ Documentation updates
- ✅ Minor code optimizations (no API changes)

**Rules:**
- Patch version increases by 1

**Example:**
* v3.7-rtk-1.0.0  →  v3.7-rtk-1.0.1   (Fixed memory leak)
* v3.7-rtk-1.0.1  →  v3.7-rtk-1.0.2   (Fixed SPI driver bug)
* v3.7-rtk-1.0.2  →  v3.7-rtk-1.0.3   (Updated documentation)