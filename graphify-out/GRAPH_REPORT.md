# Graph Report - feishin-media-sync-pro-demo  (2026-12-17)

## Corpus Check
- 37 files · ~178,318 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 4892 nodes · 11128 edges · 154 communities (101 shown, 50 thin omitted)
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 722 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `17ee1b32`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- package.json
- sync-engine.ts
- compilerOptions
- 📱 Feishin Media Sync Pro — Aplicativo Android Nativo (Portfolio Demo)
- assets/js/webgl-backgrounds.js
- _
- assets/js/vendor/three.min.js
- js/vendor/three.min.js
- _
- js/webgl-backgrounds.js
- tn
- ws
- e
- vt
- se
- .normalize
- St
- U
- ds
- .constructor
- bt
- ar
- pt
- Lc
- xc
- assets/app.js
- FloatingWidgetService
- tn
- MainActivity
- .z
- ls
- jc
- AudioPlaybackService
- W
- .copy
- ct
- At
- V
- pt
- gt
- ml
- je
- sn
- yc
- WebAppInterface
- .toJSON
- MediaSyncManager
- parseObject
- yt
- ol
- Lt
- en
- Ce
- .constructor
- ks
- .toJSON
- vt
- eh
- Lt
- MediaSyncService
- .fromArray
- wo
- gt
- pt
- yt
- le
- Ce
- tn
- yo
- nl
- .update
- ._onChangeCallback
- ct
- nc
- .update
- q
- Ne
- en
- ls
- wo
- ml
- bl
- V
- St
- ar
- bl
- manifest.json
- U
- Lc
- .fromJSON
- .rotateOnAxis
- ks
- be
- tn
- build_android_apk.sh
- q
- xc
- SyncStorage
- yc
- ws
- sn
- copy
- build_feishin_sync_assets.py
- app.js
- W
- jc
- .copy
- gradlew
- .z
- zt
- .fromJSON
- assets/demo-android-bridge.js
- DirectMemoryGovernor
- demo-android-bridge.js
- Na
- yo
- le
- nc
- be
- zl
- qo
- vercel.json
- manifest.json
- .equals
- fl
- assets/demo-sync-ui.js
- demo-sync-ui.js
- s
- copy
- Kn
- _o
- qc
- At
- qc
- Al
- bc
- Ll
- el
- ge
- pl
- bind
- Et
- an
- cn
- dn
- fn
- hn
- ln
- on
- pn
- un

## God Nodes (most connected - your core abstractions)
1. `_` - 208 edges
2. `_` - 208 edges
3. `Lt` - 135 edges
4. `Lt` - 135 edges
5. `copy()` - 128 edges
6. `copy()` - 128 edges
7. `vt` - 90 edges
8. `vt` - 90 edges
9. `ws()` - 69 edges
10. `ws()` - 69 edges

## Surprising Connections (you probably didn't know these)
- `xi()` --indirect_call--> `f()`  [INFERRED]
  android/app/src/main/assets/js/ogl.js → android/app/src/main/assets/js/vendor/three.min.js
- `ws()` --indirect_call--> `R()`  [INFERRED]
  android/app/src/main/assets/js/vendor/three.min.js → android/app/src/main/assets/js/ogl.js
- `ws()` --indirect_call--> `L()`  [INFERRED]
  android/app/src/main/assets/js/vendor/three.min.js → android/app/src/main/assets/js/ogl.js
- `j()` --indirect_call--> `Y()`  [INFERRED]
  android/app/src/main/assets/js/ogl.js → android/app/src/main/assets/js/vendor/three.min.js
- `gt()` --indirect_call--> `j()`  [INFERRED]
  android/app/src/main/assets/js/vendor/three.min.js → android/app/src/main/assets/js/ogl.js

## Import Cycles
- None detected.

## Communities (154 total, 50 thin omitted)

### Community 0 - "package.json"
Cohesion: 0.11
Nodes (17): author, bin, feishin-sync, description, engines, node, keywords, license (+9 more)

### Community 1 - "sync-engine.ts"
Cohesion: 0.26
Nodes (6): SyncEngine, CacheManager, MediaTrack, PlaylistSyncTarget, SyncConfig, SyncResult

### Community 2 - "compilerOptions"
Cohesion: 0.14
Nodes (13): compilerOptions, declaration, esModuleInterop, forceConsistentCasingInFileNames, module, moduleResolution, outDir, rootDir (+5 more)

### Community 3 - "📱 Feishin Media Sync Pro — Aplicativo Android Nativo (Portfolio Demo)"
Cohesion: 0.29
Nodes (6): 📥 Download Direto do APK de Produção:, 🛠️ Estrutura do Repositório, 🚀 Execução do Simulador Web, 📱 Feishin Media Sync Pro — Aplicativo Android Nativo (Portfolio Demo), ⚠️ Natureza do Software: Exclusivamente Android Nativo (.APK), ⚡ Recursos Nativos de Engenharia Android

### Community 4 - "assets/js/webgl-backgrounds.js"
Cohesion: 0.06
Nodes (64): buildStrandsPalette(), easePower2InOut(), getOptimizedDPR(), getShaderMinInterval(), handleStateChange(), hexToRgb(), hexToRgbArr(), initAcidSquares() (+56 more)

### Community 5 - "_"
Cohesion: 0.03
Nodes (53): _, ae(), at, bs(), bt(), ce(), ct(), dt (+45 more)

### Community 6 - "assets/js/vendor/three.min.js"
Cohesion: 0.02
Nodes (74): Ah, _allocateTargets(), ao(), _applyPMREM(), Ba, _blur(), bs, $c() (+66 more)

### Community 7 - "js/vendor/three.min.js"
Cohesion: 0.03
Nodes (62): Vr(), _allocateTargets(), ao(), _applyPMREM(), _blur(), bs, $c(), _cleanup() (+54 more)

### Community 8 - "_"
Cohesion: 0.03
Nodes (53): _, ae(), at, bs(), bt(), ce(), ct(), dt (+45 more)

### Community 9 - "js/webgl-backgrounds.js"
Cohesion: 0.06
Nodes (64): buildStrandsPalette(), easePower2InOut(), getOptimizedDPR(), getShaderMinInterval(), handleStateChange(), hexToRgb(), hexToRgbArr(), initAcidSquares() (+56 more)

### Community 10 - "tn"
Cohesion: 0.04
Nodes (12): _a, bo, Do, dt(), $e(), Ke(), ms(), Qe() (+4 more)

### Community 11 - "ws"
Cohesion: 0.05
Nodes (64): ze, br(), r(), constructor(), d(), u(), i(), dispose() (+56 more)

### Community 12 - "e"
Cohesion: 0.05
Nodes (25): bindSkeletons(), cl, dl, ic, ii, il(), load(), oc (+17 more)

### Community 13 - "vt"
Cohesion: 0.04
Nodes (3): fo(), vt, zo

### Community 14 - "se"
Cohesion: 0.03
Nodes (9): as(), Da, ia, is(), la, se, vi(), h() (+1 more)

### Community 15 - ".normalize"
Cohesion: 0.10
Nodes (8): v(), kt(), mr, tr, R(), Ut(), we(), yr

### Community 17 - "U"
Cohesion: 0.05
Nodes (15): ai(), ci(), di(), fi(), gi(), hi(), ii(), li() (+7 more)

### Community 18 - "ds"
Cohesion: 0.14
Nodes (23): ds(), F(), G(), k(), V(), z(), F(), G() (+15 more)

### Community 19 - ".constructor"
Cohesion: 0.06
Nodes (6): Aa, bt, Ra, rt, sc, Tt

### Community 20 - "bt"
Cohesion: 0.11
Nodes (7): Aa, bt, ii, li(), parseTextures(), Ra, Mt()

### Community 21 - "ar"
Cohesion: 0.07
Nodes (8): ar, dr(), kt(), mr, Ot, pr(), Ut(), yr

### Community 22 - "pt"
Cohesion: 0.07
Nodes (9): bi(), en, _i(), pt, Si(), sn, Ti(), vi() (+1 more)

### Community 23 - "Lc"
Cohesion: 0.09
Nodes (3): getInput(), getOutput(), Lc

### Community 25 - "assets/app.js"
Cohesion: 0.17
Nodes (24): ALL_SHADERS, applyShader(), bootApp(), closeShaderModal(), currentShader, fetchVpsStats(), formatBytes(), formatRelativeTime() (+16 more)

### Community 26 - "FloatingWidgetService"
Cohesion: 0.11
Nodes (10): android.annotation.SuppressLint, android.app.Service, FloatingWidgetService, Intent, Override, WakeLock, android.content.Intent, android.view.View (+2 more)

### Community 27 - "tn"
Cohesion: 0.13
Nodes (7): fr(), A(), E(), m(), p(), ns(), tn

### Community 28 - "MainActivity"
Cohesion: 0.11
Nodes (12): Intent, Override, MainActivity, android.content.BroadcastReceiver, android.os.Bundle, android.webkit.WebView, android.widget.ProgressBar, androidx.activity.result.ActivityResultLauncher (+4 more)

### Community 29 - ".z"
Cohesion: 0.08
Nodes (4): Gs(), Hs(), qs(), Xs()

### Community 32 - "AudioPlaybackService"
Cohesion: 0.14
Nodes (11): android.app.PendingIntent, AudioPlaybackService, Intent, Override, WakeLock, android.graphics.Bitmap, android.media.AudioFocusRequest, android.media.AudioManager (+3 more)

### Community 33 - "W"
Cohesion: 0.11
Nodes (6): Ds(), it, on, St, un, W

### Community 34 - ".copy"
Cohesion: 0.05
Nodes (19): cr, er, v(), he(), ke, ki(), Lt, sr() (+11 more)

### Community 35 - "ct"
Cohesion: 0.14
Nodes (4): ct(), es(), ns(), Mt()

### Community 37 - "V"
Cohesion: 0.09
Nodes (4): De(), ji(), qi(), V

### Community 39 - "gt"
Cohesion: 0.10
Nodes (26): j(), bi(), ds(), F(), G(), k(), V(), z() (+18 more)

### Community 41 - "je"
Cohesion: 0.09
Nodes (5): Ys(), ze, ec, je, jn()

### Community 45 - ".toJSON"
Cohesion: 0.14
Nodes (3): ac, r(), tc

### Community 46 - "MediaSyncManager"
Cohesion: 0.09
Nodes (13): JSONObject, LocalMediaTrack, JSONObject, FolderStats, JSONObject, MediaSyncManager, SyncListener, UploadProgressCallback (+5 more)

### Community 47 - "parseObject"
Cohesion: 0.08
Nodes (21): Ah, co(), eo(), fa, fh, go, ho(), io() (+13 more)

### Community 49 - "ol"
Cohesion: 0.07
Nodes (18): cl, hl, ic, load(), oc, ol, parse(), parseAnimations() (+10 more)

### Community 50 - "Lt"
Cohesion: 0.02
Nodes (10): S(), A(), ht(), jt(), Lt, Ne, re, rh (+2 more)

### Community 51 - "en"
Cohesion: 0.07
Nodes (13): ca, v(), en, Ga, mn, i(), Pa, setValue() (+5 more)

### Community 52 - "Ce"
Cohesion: 0.05
Nodes (8): _e(), Ce, hh, qn, updateMatrixWorld(), b(), Wl, xs

### Community 53 - ".constructor"
Cohesion: 0.08
Nodes (15): Re(), cs, gs, hs, kl, ni, Ql, us() (+7 more)

### Community 54 - "ks"
Cohesion: 0.10
Nodes (3): ge(), ks, me()

### Community 55 - ".toJSON"
Cohesion: 0.06
Nodes (8): ac, fs, Jl, Kn, sc, tc, ts(), vl()

### Community 58 - "Lt"
Cohesion: 0.03
Nodes (9): Ea(), S(), A(), ht(), Lt, re, setDirection(), setFromCamera() (+1 more)

### Community 59 - "MediaSyncService"
Cohesion: 0.13
Nodes (10): android.app.Notification, android.app.NotificationManager, CustomFileObserver, Intent, Override, MediaSyncService, android.database.ContentObserver, android.os.FileObserver (+2 more)

### Community 60 - ".fromArray"
Cohesion: 0.10
Nodes (3): Da, ia, la

### Community 61 - "wo"
Cohesion: 0.18
Nodes (3): jo, wo, xo

### Community 62 - "gt"
Cohesion: 0.20
Nodes (11): L(), tt(), bi(), fi(), li(), K(), Q(), Y() (+3 more)

### Community 63 - "pt"
Cohesion: 0.03
Nodes (6): eh, je, jt(), Mh, pt(), rh

### Community 66 - "Ce"
Cohesion: 0.03
Nodes (21): Ee(), Re(), Te(), xe(), Ce, ci, fa, gs (+13 more)

### Community 68 - "tn"
Cohesion: 0.05
Nodes (10): _a, bo, Do, dt(), $e(), ms(), Qe(), ss() (+2 more)

### Community 71 - ".update"
Cohesion: 0.09
Nodes (8): cs, Fs(), is, pn, rr, xn, gn(), o()

### Community 73 - "ct"
Cohesion: 0.16
Nodes (3): ct(), es(), ns()

### Community 74 - "nc"
Cohesion: 0.14
Nodes (3): bind(), getValue(), nc

### Community 75 - ".update"
Cohesion: 0.16
Nodes (4): cs, is, rr, Ys()

### Community 76 - "q"
Cohesion: 0.08
Nodes (10): As(), br, gr, K, kr, nr, q, Vr() (+2 more)

### Community 77 - "Ne"
Cohesion: 0.09
Nodes (3): ri(), ai, Ne

### Community 78 - "en"
Cohesion: 0.07
Nodes (10): ca, v(), en, gn(), mn, i(), setValue(), ti (+2 more)

### Community 80 - "wo"
Cohesion: 0.18
Nodes (3): jo, wo, xo

### Community 81 - "ml"
Cohesion: 0.06
Nodes (6): Al, il(), Ll, ml, nl, Rl

### Community 83 - "V"
Cohesion: 0.09
Nodes (4): De(), ji(), qi(), V

### Community 85 - "ar"
Cohesion: 0.17
Nodes (3): ar, dr(), pr()

### Community 86 - "bl"
Cohesion: 0.08
Nodes (4): bl, dc, fl, gl

### Community 87 - "manifest.json"
Cohesion: 0.20
Nodes (9): background_color, description, display, icons, name, orientation, short_name, start_url (+1 more)

### Community 88 - "U"
Cohesion: 0.05
Nodes (17): ai(), di(), Ds(), gi(), hi(), ii(), it, li() (+9 more)

### Community 89 - "Lc"
Cohesion: 0.08
Nodes (4): bc, getInput(), getOutput(), Lc

### Community 90 - ".fromJSON"
Cohesion: 0.18
Nodes (3): n(), parseShapes(), zl

### Community 91 - ".rotateOnAxis"
Cohesion: 0.20
Nodes (3): Ee(), Te(), xe()

### Community 92 - "ks"
Cohesion: 0.09
Nodes (4): ci(), ge(), ks, me()

### Community 93 - "be"
Cohesion: 0.08
Nodes (12): be(), br, gt, K, kr, nn(), nr, l() (+4 more)

### Community 94 - "tn"
Cohesion: 0.15
Nodes (6): fr(), A(), E(), m(), ns(), tn

### Community 95 - "build_android_apk.sh"
Cohesion: 0.33
Nodes (5): ANDROID_HOME, BUILD_TOOLS, JAVA_HOME, PATH, build_android_apk.sh script

### Community 96 - "q"
Cohesion: 0.09
Nodes (6): As(), en, p(), gr, q, sn

### Community 98 - "SyncStorage"
Cohesion: 0.11
Nodes (5): SyncStorage, android.content.Context, android.content.SharedPreferences, JSONArray, org.json.JSONArray

### Community 100 - "ws"
Cohesion: 0.05
Nodes (59): br(), constructor(), d(), u(), i(), dispose(), ei, s() (+51 more)

### Community 101 - "sn"
Cohesion: 0.05
Nodes (11): an, cn, dn, fn, hn, ln, on, pn (+3 more)

### Community 102 - "copy"
Cohesion: 0.03
Nodes (27): ri(), ai, as(), clone(), copy(), cs, Ea(), hs (+19 more)

### Community 103 - "build_feishin_sync_assets.py"
Cohesion: 0.70
Nodes (4): build_masters(), create_arrow(), export_all(), render_svg_to_png()

### Community 104 - "app.js"
Cohesion: 0.17
Nodes (24): ALL_SHADERS, applyShader(), bootApp(), closeShaderModal(), currentShader, fetchVpsStats(), formatBytes(), formatRelativeTime() (+16 more)

### Community 105 - "W"
Cohesion: 0.05
Nodes (15): bi(), Fs(), _i(), on, pn, pt, rn, Se() (+7 more)

### Community 107 - ".copy"
Cohesion: 0.05
Nodes (16): cr, er, he(), ke, ki(), Lt, Ot, sr() (+8 more)

### Community 108 - "gradlew"
Cohesion: 0.83
Nodes (3): gradlew script, die(), warn()

### Community 109 - ".z"
Cohesion: 0.08
Nodes (4): Gs(), Hs(), qs(), Xs()

### Community 110 - "zt"
Cohesion: 0.24
Nodes (4): Ie(), Ne(), or, zt

### Community 111 - ".fromJSON"
Cohesion: 0.10
Nodes (4): dl, el, parseSkeletons(), pl

### Community 112 - "assets/demo-android-bridge.js"
Cohesion: 0.19
Nodes (9): allocateDedicatedRam(), cancelSync(), releaseDedicatedRam(), requestBatteryOptimizationExemption(), requestStoragePermissions(), setAutoSync(), showToast(), toggleFloatingBubble() (+1 more)

### Community 113 - "DirectMemoryGovernor"
Cohesion: 0.47
Nodes (3): DirectMemoryGovernor, android.os.SharedMemory, java.nio.ByteBuffer

### Community 114 - "demo-android-bridge.js"
Cohesion: 0.15
Nodes (15): allocateDedicatedRam(), cancelSync(), click(), init(), playTone(), releaseDedicatedRam(), requestBatteryOptimizationExemption(), requestStoragePermissions() (+7 more)

### Community 115 - "Na"
Cohesion: 0.18
Nodes (5): Ba, Ko, Na, _o, to()

### Community 119 - "be"
Cohesion: 0.09
Nodes (13): be(), gt, Ie(), Ne(), nn(), or, rn, l() (+5 more)

### Community 120 - "zl"
Cohesion: 0.10
Nodes (8): n(), fo(), mo(), l(), parseShapes(), po, Yl, zl

### Community 124 - "vercel.json"
Cohesion: 0.20
Nodes (9): buildCommand, cleanUrls, framework, headers, installCommand, outputDirectory, rewrites, $schema (+1 more)

### Community 125 - "manifest.json"
Cohesion: 0.20
Nodes (9): background_color, description, display, icons, name, orientation, short_name, start_url (+1 more)

### Community 128 - "assets/demo-sync-ui.js"
Cohesion: 0.36
Nodes (6): checkApkPrompt(), closeApkModal(), createApkModal(), createSplashScreen(), exitSplash(), openApkModal()

### Community 129 - "demo-sync-ui.js"
Cohesion: 0.36
Nodes (6): checkApkPrompt(), closeApkModal(), createApkModal(), createSplashScreen(), exitSplash(), openApkModal()

### Community 130 - "s"
Cohesion: 0.36
Nodes (3): s(), l(), po

### Community 131 - "copy"
Cohesion: 0.04
Nodes (15): ci, clone(), copy(), ec, jn(), pi(), p(), Rs (+7 more)

### Community 132 - "Kn"
Cohesion: 0.14
Nodes (3): fs, Jl, Kn

### Community 143 - "bind"
Cohesion: 0.50
Nodes (3): bind(), bindSkeletons(), getValue()

## Knowledge Gaps
- **135 isolated node(s):** `NativeAndroid`, `ALL_SHADERS`, `currentShader`, `rotationQueue`, `fe` (+130 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1411 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **50 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `_` connect `_` to `le`, `.copy`, `W`, `Ce`, `assets/js/webgl-backgrounds.js`, `copy`, `.update`, `._onChangeCallback`, `je`, `q`, `U`, `V`, `ar`, `pt`, `be`, `ks`, `tn`, `.z`?**
  _High betweenness centrality (0.099) - this node is a cross-community bridge._
- **Why does `_` connect `_` to `js/vendor/three.min.js`, `js/webgl-backgrounds.js`, `ws`, `.normalize`, `V`, `Ce`, `.constructor`, `.update`, `Ne`, `ar`, `U`, `.rotateOnAxis`, `ks`, `be`, `tn`, `q`, `W`, `.copy`, `.z`, `zt`, `le`?**
  _High betweenness centrality (0.074) - this node is a cross-community bridge._
- **Why does `ws()` connect `ws` to `.copy`, `ct`, `Ce`, `yo`, `copy`, `assets/js/vendor/three.min.js`, `tn`, `e`, `vt`, `St`, `Lt`, `.constructor`, `en`, `ds`, `xc`, `.fromArray`, `gt`?**
  _High betweenness centrality (0.039) - this node is a cross-community bridge._
- **What connects `NativeAndroid`, `ALL_SHADERS`, `currentShader` to the rest of the system?**
  _135 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `package.json` be split into smaller, more focused modules?**
  _Cohesion score 0.1111111111111111 - nodes in this community are weakly interconnected._
- **Should `compilerOptions` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._
- **Should `assets/js/webgl-backgrounds.js` be split into smaller, more focused modules?**
  _Cohesion score 0.05987703822507351 - nodes in this community are weakly interconnected._