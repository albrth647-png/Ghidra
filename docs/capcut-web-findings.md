# Hallazgos: Reverse Engineering de CapCut Web (vesdk-lvapi.wasm)

Fecha: 2026-12-19
Fuente: `vesdk-lvapi.44cd84f4.wasm` (40.1 MB) + `vesdk-lvapi-opt.411c1eee.wasm` (32.8 MB) + `editor.87548950fd.js` (3.3 MB)
Metodo: GitHub Actions (runner ubuntu-latest), wabt (wasm-objdump, wasm2wat, wasm-decompile), ripgrep
Artifact: `capcut-web-evidence` (run 50415542662)

---

## 1. Motor de render: "Amaz" (AmazingFeature)

CapCut Web usa un motor de render interno llamado **Amaz** (AmazingFeature), desarrollado por ByteDance. Es el mismo motor que el desktop (VECreator.dll/videoeditor.dll) compilado a WebAssembly via Emscripten.

### API de render descubierta

```
RenderTexture()                    — textura de render
MaterialPropertyBlock()            — bloque de propiedades de material
CommandBuffer (renderCmd)          — buffer de comandos de render
  .drawMesh(mesh, model, material, subMesh, pass, block)
  .setRenderTexture(texture)
  .clearRenderTexture(clearColor, clearDepth, clearColorValue)
  .blit(source, target)
  .setGlobalTexture(name, texture)
commitCommandBuffer(cmd)           — enviar comandos a la GPU
```

### Sistema de materiales

```
Material properties:
  - intensity (float)
  - leftIntensity, rightIntensity (float, para efectos de dos colores)
  - bloomParams (BloomParams)
  - textMaterial, textShapeMaterial, textAnimateMaterial
  - bloomEffectMaterial
MaterialPropertyBlock:
  - setFloat(name, value)
  - setVec2(name, value)
  - setTexture(name, texture)
```

### Blend modes implementados (20+)

Burn, Darken, Dodge, HardLight12, Lighten, LinearBurn, LinearDodge, LinearLight14, Multiply, Overlay, PinLight, SoftLight, Substract13, plus variantes para 2 y 3 texturas.

---

## 2. 69 Feature Flags del motor de render

Extraidos de la seccion de datos del WASM. Cada flag controla un aspecto del pipeline de render.

### Shader system
- `enable_shader_async_compile_opt` — compilacion async de shaders
- `enable_shader_compiling_key_sorted` — ordenamiento de claves de compilacion
- `enable_if_comp_shader_cache` — cache de shaders IF
- `enable_metal_cross_shader_cache` — cache cross-shader en Metal
- `amg_shader_binary_cache_option` — cache binario de shaders (0=off, 1=on, -1=force clear)
- `amg_material_async_shader_fix` — fix async shader de materiales
- `enable_material_release_abort` — abort de liberacion de materiales
- `enable_amg_material_shader_refator_v1` — refactor v1 de material shader
- `ve_enable_effect_shader_compile_opt` — optimizacion de compilacion de shaders de efectos
- `enable_draw_driven_shader_build_support` — build de shaders driven por draw
- `enable_algorithm_blit_resize_shader_optimization` — optimizacion de blit resize shader
- `enable_script_decrypt_opt` — **optimizacion de descifrado de scripts**

### Texture system
- `enable_texture_async_load_opt` — carga async de texturas
- `enable_texture_sequence_preload_fix` — fix de preload de secuencias
- `enable_texture_optimize_in_agfx_proxy` — optimizacion de texturas en proxy agfx
- `enable_update_mask_texture_optimize` — optimizacion de mask texture
- `enable_auxiliary_texture_support_metal` — texturas auxiliares en Metal
- `enable_agfx_texture_native_buffer_support` — buffer nativo para texturas agfx
- `enable_new_algorithm_system_native_buffer` — buffer nativo para algoritmos
- `enable_lock_algorithmTextureCache` — lock de cache de texturas de algoritmos
- `textureseq_preload_strategy_config` — estrategia de preload de secuencias
- `text_textBG_textureFill_textureCache` — cache de textura de fondo de texto

### Render core
- `enable_render_reduce_blit` — reduccion de blit
- `enable_rendercore_agfx_flush_optimize` — flush optimize de rendercore agfx
- `enable_framebuffer_fetch` — framebuffer fetch
- `enable_multi_render_device_effect_node` — multi render device para effect nodes
- `enable_break_old_feature_in_renderCore` — romper features viejas en rendercore
- `enable_change_render_canvas_size_two` — cambio de canvas size en dos pasos
- `enable_first_frame_breakdown` — breakdown del primer frame
- `enable_first_frame_statistics` — estadisticas del primer frame
- `enable_getframedata_optimize` — optimizacion de getframedata
- `enable_bach_buffer_cache` — cache de buffer bach
- `enable_bach_output_native_texture` — textura nativa de output bach
- `enable_bach_cpu_gan_output_cpu_texture` — output CPU de GAN bach
- `enable_bach_read_fp16_pixelbuffer` — lectura fp16 de pixelbuffer bach

### Efectos y matting
- `enable_face_skip_frame` — skip de frames en face
- `enable_face_empty_skip_blit_frame_count_down` — countdown de skip de blit en face vacio
- `enable_face_empty_skip_blit_frame_num` — numero de frames de skip
- `bach_matting_delay_init_frame_count` — delay de init de matting
- `bach_general_gan_android_gpu_texture_block_list` — block list de texturas GPU para GAN
- `effectab_hybird_render_pipeline` — pipeline hibrido de render
- `effectab_use_metal_cvpixelbuffer_in_gpu_chain` — CVPixelBuffer en GPU chain
- `effectab_enable_fix_empty_devicetexture_crash` — fix de crash de device texture vacio
- `effectab_device_texture_cache_size_limit` — limite de cache de device texture

### Segment y prerender
- `enable_segment_xshader_reuse` — reuso de xshader en segment
- `ve_enable_segment_prerender_export` — prerender de segment para export
- `enable_create_texture_fail_fallback` — fallback en fallo de creacion de textura

### Otros
- `enable_get_rendererDevice_from_compute_engine` — obtener rendererDevice de compute engine
- `enable_vrsr_reset_frame_interval` — reset de intervalo VRSR
- `enable_track_enable_texture_attribute` — atributo de textura en track
- `enable_unified_midtexture_release_in_lowmemory_mode` — liberacion unificada de midtexture en low memory
- `enable_lock_algorithmTextureCache` — lock de cache de texturas de algoritmos
- `enable_texture_sequence_preload_fix` — fix de preload de secuencias
- `enable_blitTexture_in_setInputTexture` — blit texture en setInputTexture
- `enable_agfx_rendering_lib` — libreria de rendering agfx
- `enable_agfx_texture_native_buffer_support` — buffer nativo agfx
- `enable_ahardwareBuffer_fd_leak_fix` — fix de leak de fd en AHardwareBuffer
- `enable_algorithm_gpu_resize_with_buffer` — resize GPU con buffer
- `enable_auxiliary_texture_support_metal` — texturas auxiliares en Metal
- `pesm_switch_frame_tools` — switch de frame tools
- `pesm_switch_render` — switch de render
- `first_frame_force_algorithm` — forzar algoritmo en primer frame
- `host_address_for_framedebug` — direccion de host para frame debug
- `enable_render_cache_string_set_license` — licencia en render cache string
- `enable_shadow_pass_lazy_load` — lazy load de shadow pass

---

## 3. Blend modes implementados (20+)

Extraidos del shader GLSL embebido en el WASM:

Burn, Darken, Dodge, HardLight12, Lighten, LinearBurn, LinearDodge, LinearLight14, Multiply, Overlay, PinLight, SoftLight, Substract13. Cada uno con variantes para 2 y 3 texturas de entrada.

---

## 4. Feature flags en JS (editor bundle)

Descubiertos en `editor.87548950fd.js`:

- `FEATURE_FRAME_TIME_AUTO_ALIGNMENT` — alineacion automatica de tiempo de frame
- `FEATURE_SEPARATE_TRACE_MUTED_AND_SEGMENT_VOLUME` — separacion de volumen muted y segment

Ambos activados por defecto (`:!0`).

---

## 5. Sistema ABTest

El editor JS contiene un sistema completo de ABTest:
- `ABTestConfig(e, t)` — configuracion de ABTest
- `ABTestConfigSilent(e, t)` — configuracion silenciosa
- `ABTestEnable(e, t)` — habilitar ABTest
- `ABTestVar(e, ...)` — variable de ABTest
- `ABTest` — componente de login con ABTest

---

## 6. Integracion con Dreamina

El editor JS referencia `DreaminaApp` — la plataforma de generacion de contenido AI de ByteDance. Esto sugiere que CapCut Web integra Dreamina para generacion de imagenes/video AI directamente en el editor.

---

## 7. Endpoints API descubiertos

### Regionales
- `edit-api-sg.capcut.com`, `edit-api-va.capcut.com`, `edit-api-us.capcut.com`
- `edit-api-sg.capcutapi.com`, `edit-api-va.capcutapi.com`, `api.capcut.com`, `api.capcut.us`, `api.us.capcut.com`
- `commerce-api-sg.capcut.com`, `commerce-api-va.capcut.com`
- `frontier-sg.capcut.com`, `frontier-va.capcut.com` (WebSocket)
- `feed-api.capcut.com`, `feed.capcutapi.us`
- `imagex16-normal-us-ttp.capcutapi.us` (upload de imagenes)
- `commerce.us.capcut.com`

### Otros
- `dreamina.capcut.com` (AI generation)
- `login-row.www.capcut.com`, `login.us.capcut.com`
- `connect.facebook.net` (Facebook SDK)
- `accounts.google.com` (Google OAuth)

---

## 8. Sistema de materiales (JS)

El editor JS contiene un sistema completo de materiales:
- `MATERIAL`, `MATERIALS`, `MATERIAL_ACTION`, `MATERIAL_HISTORY`, `MATERIAL_INFO`
- `Material()` constructor con propiedades: bloomParams, textMaterial, textShapeMaterial, textAnimateMaterial, bloomEffectMaterial
- `MATERIALS_POLICY` — politica de materiales por region/idioma
- `FeatureRenderOrder.TextOrder` — orden de render de texto

---

## 9. WASM refs (versiones)

El editor JS y wasmPreloader referencian dos versiones del WASM:
- `vesdk-lvapi.44cd84f4.wasm` (40.1 MB) — version completa
- `vesdk-lvapi-opt.411c1eee.wasm` (32.8 MB) — version optimizada

Ambas con sus JS wrappers y workers:
- `vesdk-lvapi.d51017285e.js` / `vesdk-lvapi.c120238b70.js`
- `vesdk-lvapi.worker.f89ae47d90.mjs` / `vesdk-lvapi.worker.b8b72ab8bb.mjs`

---

## 10. Lo que NO se encontro (pendiente)

- `%SerializedFormat%@` parser: no se encontro en el WASM. Probablemente esta en el desktop DLL, no en el WASM web.
- `lvve::EncryptUtils`: no se encontro en el WASM. El cifrado de drafts es del desktop.
- Decompilacion completa del WASM: `wasm-decompile` fallo o no produjo output util. Se necesita NotDec o WaDec para decompilacion avanzada.
- `wasm2wat` no produjo firmas (posible timeout o error en el workflow).

---

## 11. Proximos pasos

1. **Mejorar workflow**: instalar NotDec para decompilacion WASM avanzada. Capturar output de wasm-decompile correctamente.
2. **PC DLL**: subir `videoeditor.dll` (63 MB) al repo Ghidra para analisis Ghidra. Buscar `%SerializedFormat%@`, render graph, shader compilation.
3. **Meishe SDK**: descargar y analizar formato `.template`.
4. **JS bundle profundo**: analizar `src-editor-*.js` bundles para mas APIs ocultas.