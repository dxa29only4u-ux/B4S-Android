# Adreno 618 stock-driver compatibility audit

Status: feasibility audit only. This document does **not** claim Vulkan 1.1 renderer support.

Target device: POCO X3 NFC, Snapdragon 732G, Adreno 618. The observed stock-driver failure reports Vulkan 1.1.128 while B4S requires Vulkan 1.3.

## Findings in the current source

1. `runtime/gpu/shadps4/video_core/renderer_vulkan/vk_platform.h` sets
   `TargetVulkanApiVersion = VK_API_VERSION_1_3`.
2. `runtime/gpu/shadps4/video_core/renderer_vulkan/vk_instance.cpp` rejects a physical device whose
   `properties.apiVersion` is below that target before calling `CreateDevice()`.
3. `Instance::CreateDevice()` unconditionally queries and creates feature/property chains containing
   `VkPhysicalDeviceVulkan13Features` and `VkPhysicalDeviceVulkan13Properties`. The enabled feature set
   includes subgroup-size control, synchronization2, dynamic rendering, shader integer dot product and
   maintenance4. A Vulkan 1.1 device cannot be treated as if those core 1.3 structures/features were available.
4. `runtime/gpu/CMakeLists.txt` compiles the renderer's host shaders with glslang
   `--target-env vulkan1.3`. Lowering only the runtime version check would therefore not make the
   renderer or its generated SPIR-V compatible with Vulkan 1.1.
5. `docs/research/stock-vulkan-drivers.md` records the tested/researched stock-driver matrix:
   Adreno 610/618/660 stock Qualcomm drivers in the surveyed range (512.819–512.863) report Vulkan 1.1,
   while newer Adreno families can report Vulkan 1.3+. The same note records push descriptors, vertex
   attribute divisor and BC texture compression on Adreno 6xx stock drivers. The user's observed
   1.1.128 is consistent with that limitation; it is not evidence of a broken GPU.

## Why a one-line bypass is unsafe

Changing the API-version assertion or pretending that the device reports 1.3 would not implement the
missing Vulkan 1.3 behavior. It could lead to invalid feature queries, failed device creation, missing
entry points, incompatible shader modules, or a later renderer crash. The driver must never be told
that unsupported core features are present.

## Work required for a real Vulkan 1.1 backend

This is a renderer backport, not a driver-name whitelist:

- Inventory every Vulkan 1.2/1.3 core command, structure, property and feature actually used by the
  renderer and host passes.
- For each use, select a supported KHR/EXT equivalent only when the device advertises the corresponding
  extension and feature; otherwise implement a legacy Vulkan 1.1 path (for example, legacy barriers
  instead of synchronization2, and render-pass/framebuffer paths instead of dynamic rendering).
- Ensure Vulkan-Hpp dispatch never calls a core 1.3 entry point on a 1.1 device.
- Produce compatible SPIR-V for the host shader set. Recompile with a lower target only after checking
  every shader's capabilities, extensions and SPIR-V version; remove or specialize shaders that require
  later functionality.
- Audit renderer dependencies such as FSR passes and UI composition for hidden 1.2/1.3 assumptions.
- Add a Vulkan capability probe and run validation plus real gameplay on Adreno 618. A successful
  instance/device creation is not sufficient; verify menus, scene transitions, textures, depth/stencil,
  post-processing and sustained gameplay.

## Current safe behavior

Keep the Vulkan 1.3 requirement and fail clearly on the stock Adreno 618 driver until the full backend
backport exists. Do not fake `apiVersion`, force-enable feature bits, or bypass the assertion.

For the POCO X3 NFC, use a Turnip build explicitly built for Adreno 618/A6xx as the practical working
backend. The APK's bundled driver documented in the development guide is an Adreno 710/720/722 build;
do not assume that binary is interchangeable with an A6xx build.

## Verification state

- Source inspection: completed for the paths listed above.
- Code changes enabling Vulkan 1.1: none.
- ARM64 build: not run.
- Device test on POCO X3 NFC: not run.

This document is a scope/feasibility record to prevent a misleading compatibility bypass from being
mistaken for a working port.

## Experimental assertion bypass (diagnostic only)

The branch also contains an opt-in probe in `vk_instance.cpp`:

- Set environment variable `BB_VK11_BYPASS=1` to skip only the Vulkan API-version assertion.
- The reported API version is not modified.
- No Vulkan 1.2/1.3 feature is force-enabled.
- The default behavior remains unchanged when the variable is unset.
- This is expected to expose the next blocker during device creation; it is not a compatibility fix.

Do not distribute this as a working stock-driver mode. If it proceeds past the assertion, capture the complete log
from startup through the next failure. In particular, watch for unsupported feature-chain queries, missing
device extensions, failed logical-device creation, and shader-module/pipeline failures.
