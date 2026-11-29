# Graph Report - feishin-media-sync-pro-demo  (2026-11-29)

## Corpus Check
- 37 files · ~177,312 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 4883 nodes · 11111 edges · 139 communities (100 shown, 34 thin omitted)
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 719 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `e32dcf87`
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
- constructor
- load
- vt
- .toJSON
- se
- St
- U
- ws
- copy
- .constructor
- ar
- pt
- Lc
- xc
- app.js
- FloatingWidgetService
- tn
- MainActivity
- .z
- jc
- AudioPlaybackService
- W
- .intersectMeshes
- ct
- ._onChangeCallback
- .copy
- .copy
- ws
- nl
- .intersectMeshes
- sn
- yc
- WebAppInterface
- ls
- MediaSyncManager
- ml
- yt
- e
- Lt
- yt
- Ce
- .fromJSON
- ks
- Kn
- vt
- pt
- copy
- MediaSyncService
- ol
- ._update
- .update
- pt
- ml
- le
- Ce
- tn
- yo
- At
- q
- mr
- .dispatchEvent
- nc
- At
- be
- .equals
- en
- Lt
- ._update
- nl
- bl
- V
- St
- ar
- bl
- manifest.json
- U
- Lc
- .toJSON
- W
- ks
- be
- tn
- build_android_apk.sh
- q
- xc
- SyncStorage
- yc
- constructor
- sn
- Kn
- build_feishin_sync_assets.py
- app.js
- pt
- jc
- V
- gradlew
- .z
- .update
- ls
- assets/demo-android-bridge.js
- DirectMemoryGovernor
- demo-android-bridge.js
- qc
- yo
- le
- nc
- .fromJSON
- .rotateOnAxis
- Na
- vercel.json
- manifest.json
- fl
- .rotateOnAxis
- assets/demo-sync-ui.js
- demo-sync-ui.js
- fl
- fo
- bc
- Al
- ic
- Zc
- rc
- Zc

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
- `et()` --indirect_call--> `S()`  [INFERRED]
  android/app/src/main/assets/js/ogl.js → android/app/src/main/assets/js/vendor/three.min.js
- `et()` --indirect_call--> `Y()`  [INFERRED]
  android/app/src/main/assets/js/ogl.js → android/app/src/main/assets/js/vendor/three.min.js
- `xs()` --indirect_call--> `Y()`  [INFERRED]
  android/app/src/main/assets/js/ogl.js → android/app/src/main/assets/js/vendor/three.min.js

## Import Cycles
- None detected.

## Communities (139 total, 34 thin omitted)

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
Nodes (61): buildStrandsPalette(), easePower2InOut(), getOptimizedDPR(), hexToRgb(), hexToRgbArr(), initAcidSquares(), initAntigravity(), initAurora() (+53 more)

### Community 5 - "_"
Cohesion: 0.03
Nodes (51): _, ae(), at, bs(), bt(), ce(), ct(), dt (+43 more)

### Community 6 - "assets/js/vendor/three.min.js"
Cohesion: 0.02
Nodes (84): Vr(), _a, Ah, _allocateTargets(), ao(), _applyPMREM(), Ba, _blur() (+76 more)

### Community 7 - "js/vendor/three.min.js"
Cohesion: 0.02
Nodes (77): Vr(), _a, Ah, _allocateTargets(), ao(), _applyPMREM(), _blur(), br() (+69 more)

### Community 8 - "_"
Cohesion: 0.03
Nodes (52): _, ae(), at, bs(), bt(), ce(), ct(), dt (+44 more)

### Community 9 - "js/webgl-backgrounds.js"
Cohesion: 0.06
Nodes (62): gt, buildStrandsPalette(), easePower2InOut(), getOptimizedDPR(), hexToRgb(), hexToRgbArr(), initAcidSquares(), initAntigravity() (+54 more)

### Community 10 - "tn"
Cohesion: 0.05
Nodes (9): bo, dt(), $e(), ms(), Qe(), Rs, ss(), tn (+1 more)

### Community 11 - "constructor"
Cohesion: 0.07
Nodes (44): r(), ci, constructor(), d(), u(), y(), t(), gi() (+36 more)

### Community 12 - "load"
Cohesion: 0.17
Nodes (9): cl, load(), oc, parse(), parseAnimations(), parseGeometries(), parseShapes(), parseSkeletons() (+1 more)

### Community 13 - "vt"
Cohesion: 0.03
Nodes (7): hs, kl, Ql, us(), w(), vt, Yl

### Community 14 - ".toJSON"
Cohesion: 0.09
Nodes (3): ac, la, tc

### Community 15 - "se"
Cohesion: 0.04
Nodes (14): en, hh, ia, V(), _s(), n(), se, Si() (+6 more)

### Community 17 - "U"
Cohesion: 0.05
Nodes (17): ai(), ci(), di(), fi(), gi(), hi(), ii(), li() (+9 more)

### Community 18 - "ws"
Cohesion: 0.05
Nodes (52): j(), L(), tt(), bi(), bs, dispose(), ds(), F() (+44 more)

### Community 19 - "copy"
Cohesion: 0.04
Nodes (9): ri(), ai, clone(), copy(), ec, je, jn(), sc (+1 more)

### Community 20 - ".constructor"
Cohesion: 0.04
Nodes (18): Re(), Aa, bt, ei, gs, la, li(), y() (+10 more)

### Community 21 - "ar"
Cohesion: 0.16
Nodes (3): ar, dr(), pr()

### Community 22 - "pt"
Cohesion: 0.08
Nodes (9): bi(), _i(), pn, pt, Se(), Si(), Ti(), vi() (+1 more)

### Community 23 - "Lc"
Cohesion: 0.10
Nodes (3): getInput(), getOutput(), Lc

### Community 25 - "app.js"
Cohesion: 0.18
Nodes (22): ALL_SHADERS, applyShader(), bootApp(), closeShaderModal(), currentShader, fetchVpsStats(), formatBytes(), formatRelativeTime() (+14 more)

### Community 26 - "FloatingWidgetService"
Cohesion: 0.11
Nodes (10): android.annotation.SuppressLint, android.app.Service, FloatingWidgetService, Intent, Override, WakeLock, android.content.Intent, android.view.View (+2 more)

### Community 27 - "tn"
Cohesion: 0.11
Nodes (9): fr(), A(), E(), m(), v(), ns(), tn, tr (+1 more)

### Community 28 - "MainActivity"
Cohesion: 0.10
Nodes (12): Intent, Override, MainActivity, android.content.BroadcastReceiver, android.os.Bundle, android.webkit.WebView, android.widget.ProgressBar, androidx.activity.result.ActivityResultLauncher (+4 more)

### Community 29 - ".z"
Cohesion: 0.08
Nodes (4): Gs(), Hs(), qs(), Xs()

### Community 31 - "jc"
Cohesion: 0.05
Nodes (5): bind(), bindSkeletons(), getValue(), jc, qc

### Community 32 - "AudioPlaybackService"
Cohesion: 0.14
Nodes (11): android.app.PendingIntent, AudioPlaybackService, Intent, Override, WakeLock, android.graphics.Bitmap, android.media.AudioFocusRequest, android.media.AudioManager (+3 more)

### Community 33 - "W"
Cohesion: 0.11
Nodes (6): Ds(), it, on, St, un, W

### Community 34 - ".intersectMeshes"
Cohesion: 0.14
Nodes (3): cr, Fs(), ki()

### Community 35 - "ct"
Cohesion: 0.14
Nodes (4): ct(), es(), ns(), Mt()

### Community 37 - ".copy"
Cohesion: 0.04
Nodes (30): er, fr(), A(), E(), m(), v(), he(), Ie() (+22 more)

### Community 38 - ".copy"
Cohesion: 0.06
Nodes (18): er, he(), Ie(), ke, Lt, Ne(), or, Ot (+10 more)

### Community 39 - "ws"
Cohesion: 0.05
Nodes (57): j(), bi(), bs, dispose(), ds(), F(), G(), k() (+49 more)

### Community 40 - "nl"
Cohesion: 0.12
Nodes (3): il(), Ll, nl

### Community 41 - ".intersectMeshes"
Cohesion: 0.15
Nodes (3): cr, Fs(), ki()

### Community 42 - "sn"
Cohesion: 0.05
Nodes (11): an, cn, dn, fn, hn, ln, on, pn (+3 more)

### Community 46 - "MediaSyncManager"
Cohesion: 0.08
Nodes (13): JSONObject, LocalMediaTrack, JSONObject, FolderStats, JSONObject, MediaSyncManager, SyncListener, UploadProgressCallback (+5 more)

### Community 47 - "ml"
Cohesion: 0.10
Nodes (3): ml, pl, Rl

### Community 48 - "yt"
Cohesion: 0.06
Nodes (4): ct(), es(), ns(), yt

### Community 49 - "e"
Cohesion: 0.05
Nodes (28): bindSkeletons(), cl, i(), dl, ei, hl, ic, ii (+20 more)

### Community 50 - "Lt"
Cohesion: 0.03
Nodes (12): as(), Ea(), S(), A(), ht(), is(), Lt, Ne (+4 more)

### Community 52 - "Ce"
Cohesion: 0.03
Nodes (16): _e(), Ce, Da, ge, hh, ia, qn, rt (+8 more)

### Community 53 - ".fromJSON"
Cohesion: 0.11
Nodes (4): n(), el, parseShapes(), zl

### Community 54 - "ks"
Cohesion: 0.10
Nodes (3): ge(), ks, me()

### Community 55 - "Kn"
Cohesion: 0.13
Nodes (4): fs, Jl, Kn, Yl

### Community 57 - "pt"
Cohesion: 0.04
Nodes (5): eh, jt(), Mh, pt(), Dt()

### Community 58 - "copy"
Cohesion: 0.03
Nodes (22): Aa, ai, bo, bt, clone(), copy(), cs, ec (+14 more)

### Community 59 - "MediaSyncService"
Cohesion: 0.13
Nodes (10): android.app.Notification, android.app.NotificationManager, CustomFileObserver, Intent, Override, MediaSyncService, android.database.ContentObserver, android.os.FileObserver (+2 more)

### Community 60 - "ol"
Cohesion: 0.12
Nodes (8): hl, ol, parseImages(), setTexturePath(), sl, uc, ul, vc

### Community 62 - ".update"
Cohesion: 0.16
Nodes (4): cs, is, rr, Ys()

### Community 63 - "pt"
Cohesion: 0.04
Nodes (4): eh, Mh, mo(), pt()

### Community 66 - "Ce"
Cohesion: 0.04
Nodes (16): _e(), Ce, ci, fa, $l, parseObject(), pi(), p() (+8 more)

### Community 68 - "tn"
Cohesion: 0.05
Nodes (9): Do, dt(), $e(), Ke(), ms(), Qe(), ss(), tn (+1 more)

### Community 69 - "yo"
Cohesion: 0.14
Nodes (3): jo, qo, yo

### Community 71 - "q"
Cohesion: 0.09
Nodes (6): As(), en, p(), gr, q, sn

### Community 72 - "mr"
Cohesion: 0.15
Nodes (4): kt(), mr, Ut(), yr

### Community 73 - ".dispatchEvent"
Cohesion: 0.13
Nodes (5): Re(), gs, ts(), v(), ys

### Community 76 - "be"
Cohesion: 0.08
Nodes (12): be(), br, gt, K, kr, nn(), nr, rn (+4 more)

### Community 77 - ".equals"
Cohesion: 0.10
Nodes (5): n(), mo(), l(), po, zl

### Community 78 - "en"
Cohesion: 0.05
Nodes (13): ri(), ca, v(), en, Ga, gn(), o(), mn (+5 more)

### Community 79 - "Lt"
Cohesion: 0.02
Nodes (15): ze, as(), Ea(), S(), A(), ht(), is(), je (+7 more)

### Community 80 - "._update"
Cohesion: 0.11
Nodes (4): Ko, _o, wo, xo

### Community 83 - "V"
Cohesion: 0.08
Nodes (4): De(), ji(), qi(), V

### Community 85 - "ar"
Cohesion: 0.08
Nodes (7): ar, dr(), kt(), mr, pr(), Ut(), yr

### Community 87 - "manifest.json"
Cohesion: 0.20
Nodes (9): background_color, description, display, icons, name, orientation, short_name, start_url (+1 more)

### Community 88 - "U"
Cohesion: 0.05
Nodes (16): ai(), ci(), di(), fi(), gi(), hi(), ii(), li() (+8 more)

### Community 89 - "Lc"
Cohesion: 0.08
Nodes (4): bc, getInput(), getOutput(), Lc

### Community 90 - ".toJSON"
Cohesion: 0.08
Nodes (4): ac, Al, el, tc

### Community 91 - "W"
Cohesion: 0.11
Nodes (6): Ds(), it, on, St, un, W

### Community 92 - "ks"
Cohesion: 0.10
Nodes (3): ge(), ks, me()

### Community 93 - "be"
Cohesion: 0.09
Nodes (10): be(), br, K, kr, nr, rn, l(), zr (+2 more)

### Community 95 - "build_android_apk.sh"
Cohesion: 0.33
Nodes (5): ANDROID_HOME, BUILD_TOOLS, JAVA_HOME, PATH, build_android_apk.sh script

### Community 96 - "q"
Cohesion: 0.09
Nodes (6): As(), en, p(), gr, q, sn

### Community 98 - "SyncStorage"
Cohesion: 0.13
Nodes (5): SyncStorage, android.content.Context, android.content.SharedPreferences, JSONArray, org.json.JSONArray

### Community 100 - "constructor"
Cohesion: 0.05
Nodes (49): ze, br(), ca, r(), co(), constructor(), d(), u() (+41 more)

### Community 101 - "sn"
Cohesion: 0.05
Nodes (11): an, cn, dn, fn, hn, ln, on, pn (+3 more)

### Community 102 - "Kn"
Cohesion: 0.11
Nodes (4): fs, Jl, Kn, vl()

### Community 103 - "build_feishin_sync_assets.py"
Cohesion: 0.70
Nodes (4): build_masters(), create_arrow(), export_all(), render_svg_to_png()

### Community 104 - "app.js"
Cohesion: 0.18
Nodes (22): ALL_SHADERS, applyShader(), bootApp(), closeShaderModal(), currentShader, fetchVpsStats(), formatBytes(), formatRelativeTime() (+14 more)

### Community 105 - "pt"
Cohesion: 0.08
Nodes (9): bi(), _i(), pn, pt, Se(), Si(), Ti(), vi() (+1 more)

### Community 107 - "V"
Cohesion: 0.08
Nodes (4): De(), ji(), qi(), V

### Community 108 - "gradlew"
Cohesion: 0.83
Nodes (3): gradlew script, die(), warn()

### Community 109 - ".z"
Cohesion: 0.08
Nodes (4): Gs(), Hs(), qs(), Xs()

### Community 110 - ".update"
Cohesion: 0.16
Nodes (4): cs, is, rr, Ys()

### Community 112 - "assets/demo-android-bridge.js"
Cohesion: 0.19
Nodes (9): allocateDedicatedRam(), cancelSync(), releaseDedicatedRam(), requestBatteryOptimizationExemption(), requestStoragePermissions(), setAutoSync(), showToast(), toggleFloatingBubble() (+1 more)

### Community 113 - "DirectMemoryGovernor"
Cohesion: 0.47
Nodes (3): DirectMemoryGovernor, android.os.SharedMemory, java.nio.ByteBuffer

### Community 114 - "demo-android-bridge.js"
Cohesion: 0.15
Nodes (15): allocateDedicatedRam(), cancelSync(), click(), init(), playTone(), releaseDedicatedRam(), requestBatteryOptimizationExemption(), requestStoragePermissions() (+7 more)

### Community 116 - "yo"
Cohesion: 0.14
Nodes (3): jo, qo, yo

### Community 118 - "nc"
Cohesion: 0.13
Nodes (3): bind(), getValue(), nc

### Community 120 - ".rotateOnAxis"
Cohesion: 0.20
Nodes (3): Ee(), Te(), xe()

### Community 121 - "Na"
Cohesion: 0.18
Nodes (5): Ba, Ko, Na, _o, to()

### Community 124 - "vercel.json"
Cohesion: 0.20
Nodes (9): buildCommand, cleanUrls, framework, headers, installCommand, outputDirectory, rewrites, $schema (+1 more)

### Community 125 - "manifest.json"
Cohesion: 0.20
Nodes (9): background_color, description, display, icons, name, orientation, short_name, start_url (+1 more)

### Community 127 - ".rotateOnAxis"
Cohesion: 0.22
Nodes (3): Ee(), Te(), xe()

### Community 128 - "assets/demo-sync-ui.js"
Cohesion: 0.36
Nodes (6): checkApkPrompt(), closeApkModal(), createApkModal(), createSplashScreen(), exitSplash(), openApkModal()

### Community 129 - "demo-sync-ui.js"
Cohesion: 0.36
Nodes (6): checkApkPrompt(), closeApkModal(), createApkModal(), createSplashScreen(), exitSplash(), openApkModal()

### Community 131 - "fo"
Cohesion: 0.32
Nodes (3): fo(), l(), po

## Knowledge Gaps
- **131 isolated node(s):** `NativeAndroid`, `ALL_SHADERS`, `currentShader`, `fe`, `Ei` (+126 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1407 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **34 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `_` connect `_` to `assets/js/webgl-backgrounds.js`, `assets/js/vendor/three.min.js`, `U`, `copy`, `.constructor`, `ar`, `pt`, `tn`, `.z`, `W`, `.intersectMeshes`, `._onChangeCallback`, `.copy`, `ks`, `.update`, `le`, `Ce`, `q`, `mr`, `be`, `V`, `constructor`, `.rotateOnAxis`?**
  _High betweenness centrality (0.087) - this node is a cross-community bridge._
- **Why does `_` connect `_` to `js/vendor/three.min.js`, `js/webgl-backgrounds.js`, `.copy`, `.intersectMeshes`, `Ce`, `.dispatchEvent`, `en`, `Lt`, `ar`, `U`, `W`, `ks`, `be`, `tn`, `q`, `pt`, `V`, `.z`, `.update`, `le`, `.rotateOnAxis`?**
  _High betweenness centrality (0.063) - this node is a cross-community bridge._
- **Why does `ws()` connect `ws` to `Ce`, `ct`, `constructor`, `yo`, `assets/js/vendor/three.min.js`, `tn`, `vt`, `se`, `St`, `Lt`, `copy`, `.constructor`, `pt`, `tn`?**
  _High betweenness centrality (0.038) - this node is a cross-community bridge._
- **What connects `NativeAndroid`, `ALL_SHADERS`, `currentShader` to the rest of the system?**
  _131 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `package.json` be split into smaller, more focused modules?**
  _Cohesion score 0.1111111111111111 - nodes in this community are weakly interconnected._
- **Should `compilerOptions` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._
- **Should `assets/js/webgl-backgrounds.js` be split into smaller, more focused modules?**
  _Cohesion score 0.06253585771658061 - nodes in this community are weakly interconnected._