* **(optional for some undetected device in self-build, eg, gfx90c or gfx90c:xnack- (Most cases, you may try use upstream llama.cpp build with vulkan rather than ollama ):** Enable `HSA_OVERRIDE_GFX_VERSION` ,Important edit [discover](https://github.com/likelovewant/ollama-for-amd/tree/main/discover)
/amd_windows.go line 138 - line 144

```
if !slices.Contains[[]string, string](supported, strings.Split(gfx, ":")[0]) {
			reason := fmt.Sprintf("amdgpu is not supported (supported types:%s)", supported)
			slog.Warn(reason, "gpu_type", gfx, "gpu", gpuInfo.ID, "library", libDir)
			unsupportedGPUs = append(unsupportedGPUs, UnsupportedGPUInfo{
				GpuInfo: gpuInfo.GpuInfo,
				Reason:  reason,
			})
			// HSA_OVERRIDE_GFX_VERSION not supported on windows
                        continue
```

replace the content in [`v0.3.13/gpu/amd_windows.go`](https://github.com/likelovewant/ollama-for-amd/blob/v0.3.13/gpu/amd_windows.go) line 94-line 100
```
		if gfxOverride == "" {
			// Strip off Target Features when comparing
			if !slices.Contains[[]string, string](supported, strings.Split(gfx, ":")[0]) {
				slog.Warn("amdgpu is not supported", "gpu", i, "gpu_type", gfx, "library", libDir, "supported_types", supported)
				// TODO - consider discrete markdown just for ROCM troubleshooting?
				slog.Warn("See https://github.com/ollama/ollama/blob/main/docs/troubleshooting.md for HSA_OVERRIDE_GFX_VERSION usage")
				continue
```
