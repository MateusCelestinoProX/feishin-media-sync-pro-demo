# Graph Report - feishin-media-sync-pro-demo  (2026-12-15)

## Corpus Check
- 37 files · ~177,685 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 4886 nodes · 11115 edges · 137 communities (102 shown, 33 thin omitted)
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 719 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `2507a863`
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
- e
- vt
- se
- se
- St
- U
- ws
- .constructor
- .constructor
- ar
- W
- Lc
- xc
- assets/app.js
- FloatingWidgetService
- tn
- MainActivity
- .z
- en
- jc
- AudioPlaybackService
- it
- .copy
- ct
- At
- V
- ke
- ws
- ml
- Lt
- sn
- yc
- WebAppInterface
- parseObject
- MediaSyncManager
- parseObject
- yt
- e
- copy
- update
- Ce
- .constructor
- ks
- Kn
- vt
- pt
- copy
- MediaSyncService
- n
- wo
- re
- pt
- Ne
- le
- Ce
- .applyMatrix4
- tn
- yo
- At
- q
- fe
- bt
- nc
- mr
- .update
- jt
- en
- Lt
- wo
- ml
- jt
- V
- St
- ar
- updateMatrixWorld
- manifest.json
- U
- Lc
- .toJSON
- it
- ks
- .update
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
- W
- jc
- .copy
- gradlew
- .z
- .updateWorldMatrix
- .toJSON
- assets/demo-android-bridge.js
- DirectMemoryGovernor
- demo-android-bridge.js
- qo
- yo
- le
- nc
- be
- fo
- .rotateOnAxis
- vercel.json
- manifest.json
- xs
- .constructor
- assets/demo-sync-ui.js
- demo-sync-ui.js
- Wl
- re
- .constructor
- ._onChangeCallback
- qo
- zt
- mo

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

## Communities (137 total, 33 thin omitted)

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
Cohesion: 0.03
Nodes (62): Vr(), _allocateTargets(), _applyPMREM(), Ba, bind(), bindSkeletons(), _blur(), $c() (+54 more)

### Community 7 - "js/vendor/three.min.js"
Cohesion: 0.03
Nodes (63): Vr(), _allocateTargets(), _applyPMREM(), Ba, bind(), bindSkeletons(), _blur(), $c() (+55 more)

### Community 8 - "_"
Cohesion: 0.03
Nodes (53): _, ae(), at, bs(), bt(), ce(), ct(), dt (+45 more)

### Community 9 - "js/webgl-backgrounds.js"
Cohesion: 0.06
Nodes (62): gt, buildStrandsPalette(), easePower2InOut(), getOptimizedDPR(), hexToRgb(), hexToRgbArr(), initAcidSquares(), initAntigravity() (+54 more)

### Community 10 - "tn"
Cohesion: 0.04
Nodes (12): bo, Do, dt(), $e(), fl, gl, is(), ms() (+4 more)

### Community 11 - "constructor"
Cohesion: 0.07
Nodes (35): br(), constructor(), d(), u(), v(), dc, i(), y() (+27 more)

### Community 12 - "e"
Cohesion: 0.05
Nodes (28): bt, cl, ei, hl, ic, ii, il(), li() (+20 more)

### Community 13 - "vt"
Cohesion: 0.04
Nodes (5): fo(), Rs, Vs, vt, zo

### Community 14 - "se"
Cohesion: 0.07
Nodes (3): as(), os(), se

### Community 15 - "se"
Cohesion: 0.03
Nodes (13): dl, ia, la, oi(), r(), se, ta, M() (+5 more)

### Community 16 - "St"
Cohesion: 0.04
Nodes (4): kl, Ql, St, Yl

### Community 17 - "U"
Cohesion: 0.05
Nodes (16): ai(), ci(), di(), fi(), gi(), hi(), ii(), li() (+8 more)

### Community 18 - "ws"
Cohesion: 0.06
Nodes (47): bi(), bs, dispose(), ds(), F(), G(), k(), V() (+39 more)

### Community 19 - ".constructor"
Cohesion: 0.08
Nodes (3): Aa, clone(), Tt

### Community 20 - ".constructor"
Cohesion: 0.05
Nodes (8): clone(), hs, kl, Ql, sc, Tt, us(), w()

### Community 21 - "ar"
Cohesion: 0.16
Nodes (3): ar, dr(), pr()

### Community 22 - "W"
Cohesion: 0.06
Nodes (14): bi(), Fs(), _i(), on, pn, pt, rn, Si() (+6 more)

### Community 23 - "Lc"
Cohesion: 0.08
Nodes (4): bc, getInput(), getOutput(), Lc

### Community 25 - "assets/app.js"
Cohesion: 0.17
Nodes (24): ALL_SHADERS, applyShader(), bootApp(), closeShaderModal(), currentShader, fetchVpsStats(), formatBytes(), formatRelativeTime() (+16 more)

### Community 26 - "FloatingWidgetService"
Cohesion: 0.11
Nodes (12): android.annotation.SuppressLint, android.app.Service, FloatingWidgetService, Intent, Override, WakeLock, android.content.Intent, android.os.IBinder (+4 more)

### Community 27 - "tn"
Cohesion: 0.13
Nodes (7): cs, fr(), A(), E(), m(), ns(), tn

### Community 28 - "MainActivity"
Cohesion: 0.11
Nodes (12): Intent, Override, MainActivity, android.content.BroadcastReceiver, android.os.Bundle, android.webkit.WebView, android.widget.ProgressBar, androidx.activity.result.ActivityResultLauncher (+4 more)

### Community 29 - ".z"
Cohesion: 0.09
Nodes (3): Gs(), Hs(), Xs()

### Community 30 - "en"
Cohesion: 0.05
Nodes (11): ri(), Ys(), Ea(), en, Ga, hh, jn(), ls() (+3 more)

### Community 32 - "AudioPlaybackService"
Cohesion: 0.15
Nodes (10): android.app.PendingIntent, AudioPlaybackService, Intent, Override, WakeLock, android.graphics.Bitmap, android.media.AudioFocusRequest, android.media.AudioManager (+2 more)

### Community 33 - "it"
Cohesion: 0.12
Nodes (6): Ds(), it, or, Os(), Rt(), St

### Community 34 - ".copy"
Cohesion: 0.05
Nodes (20): cr, v(), he(), ki(), Lt, nn(), Ot, sr() (+12 more)

### Community 35 - "ct"
Cohesion: 0.09
Nodes (4): ct(), es(), ns(), qc

### Community 37 - "V"
Cohesion: 0.06
Nodes (13): cr, De(), ki(), nn(), qi(), sr(), C(), et() (+5 more)

### Community 38 - "ke"
Cohesion: 0.07
Nodes (9): er, Ie(), ke, kt(), mr, Ne(), Ut(), yr (+1 more)

### Community 39 - "ws"
Cohesion: 0.06
Nodes (50): bi(), bs, ds(), F(), G(), k(), V(), z() (+42 more)

### Community 40 - "ml"
Cohesion: 0.06
Nodes (5): Al, Ll, ml, nl, Rl

### Community 42 - "sn"
Cohesion: 0.04
Nodes (12): ac, an, cn, dn, fn, hn, ln, on (+4 more)

### Community 45 - "parseObject"
Cohesion: 0.06
Nodes (26): _a, Ah, ao(), co(), eo(), fa, fh, go (+18 more)

### Community 46 - "MediaSyncManager"
Cohesion: 0.10
Nodes (12): JSONObject, LocalMediaTrack, FolderStats, JSONObject, MediaSyncManager, SyncListener, UploadProgressCallback, android.os.Handler (+4 more)

### Community 47 - "parseObject"
Cohesion: 0.08
Nodes (21): Ah, ao(), co(), eo(), fa, ho(), io(), ja() (+13 more)

### Community 49 - "e"
Cohesion: 0.06
Nodes (22): cl, hl, ic, il(), load(), oc, ol, or() (+14 more)

### Community 50 - "copy"
Cohesion: 0.09
Nodes (5): as(), copy(), ec, S(), A()

### Community 51 - "update"
Cohesion: 0.05
Nodes (21): qs(), ci, cs, fi(), Mh, ni, pi(), p() (+13 more)

### Community 52 - "Ce"
Cohesion: 0.05
Nodes (10): Ee(), Re(), Te(), we(), xe(), Ce, qn, sh (+2 more)

### Community 53 - ".constructor"
Cohesion: 0.08
Nodes (8): gs, la, mi(), y(), v(), x(), y(), ys

### Community 54 - "ks"
Cohesion: 0.10
Nodes (3): ge(), ks, me()

### Community 55 - "Kn"
Cohesion: 0.09
Nodes (5): fs, Jl, Kn, vl(), Yl

### Community 58 - "copy"
Cohesion: 0.05
Nodes (9): ri(), ai, copy(), ec, S(), A(), Ne, M() (+1 more)

### Community 59 - "MediaSyncService"
Cohesion: 0.12
Nodes (10): android.app.Notification, android.app.NotificationManager, JSONObject, CustomFileObserver, Intent, Override, MediaSyncService, android.database.ContentObserver (+2 more)

### Community 60 - "n"
Cohesion: 0.09
Nodes (6): ze, hr(), ht(), je, lr(), n()

### Community 61 - "wo"
Cohesion: 0.18
Nodes (3): jo, wo, xo

### Community 66 - "Ce"
Cohesion: 0.08
Nodes (4): Ee(), Re(), Ce, sh

### Community 67 - ".applyMatrix4"
Cohesion: 0.08
Nodes (5): Ea(), Ga, ls(), setFromCamera(), wh()

### Community 68 - "tn"
Cohesion: 0.03
Nodes (19): _a, bo, ca, cs, Do, dt(), $e(), fh (+11 more)

### Community 71 - "q"
Cohesion: 0.09
Nodes (6): As(), en, p(), gr, q, sn

### Community 72 - "fe"
Cohesion: 0.11
Nodes (3): pe, we(), fe

### Community 73 - "bt"
Cohesion: 0.04
Nodes (21): Aa, bt, ct(), dispose(), ei, s(), es(), gn() (+13 more)

### Community 75 - "mr"
Cohesion: 0.15
Nodes (4): kt(), mr, Ut(), yr

### Community 76 - ".update"
Cohesion: 0.08
Nodes (7): br, is, K, kr, nr, rr, zr

### Community 78 - "en"
Cohesion: 0.07
Nodes (11): ci, en, Et, jn(), ni, pi(), p(), Si() (+3 more)

### Community 79 - "Lt"
Cohesion: 0.04
Nodes (4): ze, ht(), je, Lt

### Community 80 - "wo"
Cohesion: 0.18
Nodes (3): jo, wo, xo

### Community 81 - "ml"
Cohesion: 0.06
Nodes (4): bl, Ll, ml, nl

### Community 83 - "V"
Cohesion: 0.08
Nodes (4): De(), ji(), qi(), V

### Community 85 - "ar"
Cohesion: 0.19
Nodes (3): ar, dr(), pr()

### Community 86 - "updateMatrixWorld"
Cohesion: 0.18
Nodes (3): _s(), n(), updateMatrixWorld()

### Community 87 - "manifest.json"
Cohesion: 0.20
Nodes (9): background_color, description, display, icons, name, orientation, short_name, start_url (+1 more)

### Community 88 - "U"
Cohesion: 0.06
Nodes (14): ai(), ci(), di(), gi(), hi(), ii(), li(), mi() (+6 more)

### Community 89 - "Lc"
Cohesion: 0.08
Nodes (4): bc, getInput(), getOutput(), Lc

### Community 90 - ".toJSON"
Cohesion: 0.05
Nodes (9): r(), n(), el, parseShapes(), pl, sc, tc, ts() (+1 more)

### Community 91 - "it"
Cohesion: 0.15
Nodes (3): Ds(), it, St

### Community 92 - "ks"
Cohesion: 0.10
Nodes (3): ge(), ks, me()

### Community 93 - ".update"
Cohesion: 0.07
Nodes (9): br, cs, is, K, kr, nr, rr, Ys() (+1 more)

### Community 94 - "tn"
Cohesion: 0.15
Nodes (6): fr(), A(), E(), m(), ns(), tn

### Community 95 - "build_android_apk.sh"
Cohesion: 0.33
Nodes (5): ANDROID_HOME, BUILD_TOOLS, JAVA_HOME, PATH, build_android_apk.sh script

### Community 96 - "q"
Cohesion: 0.10
Nodes (6): As(), en, p(), gr, q, sn

### Community 98 - "SyncStorage"
Cohesion: 0.11
Nodes (5): SyncStorage, android.content.Context, android.content.SharedPreferences, JSONArray, org.json.JSONArray

### Community 100 - "constructor"
Cohesion: 0.07
Nodes (39): br(), ca, constructor(), d(), u(), Da, v(), dc (+31 more)

### Community 101 - "sn"
Cohesion: 0.04
Nodes (12): an, cn, dn, fn, hn, ln, Mh, on (+4 more)

### Community 102 - "Kn"
Cohesion: 0.11
Nodes (4): fs, Jl, Kn, vl()

### Community 103 - "build_feishin_sync_assets.py"
Cohesion: 0.70
Nodes (4): build_masters(), create_arrow(), export_all(), render_svg_to_png()

### Community 104 - "app.js"
Cohesion: 0.17
Nodes (24): ALL_SHADERS, applyShader(), bootApp(), closeShaderModal(), currentShader, fetchVpsStats(), formatBytes(), formatRelativeTime() (+16 more)

### Community 105 - "W"
Cohesion: 0.05
Nodes (20): be(), bi(), Fs(), _i(), on, pn, pt, rn (+12 more)

### Community 106 - "jc"
Cohesion: 0.05
Nodes (4): Da, ia, jc, ta

### Community 107 - ".copy"
Cohesion: 0.06
Nodes (13): er, v(), he(), ji(), ke, Lt, Ot, j() (+5 more)

### Community 108 - "gradlew"
Cohesion: 0.83
Nodes (3): gradlew script, die(), warn()

### Community 109 - ".z"
Cohesion: 0.09
Nodes (3): Gs(), Hs(), Xs()

### Community 111 - ".toJSON"
Cohesion: 0.03
Nodes (15): ac, Al, r(), n(), dl, el, fl, gl (+7 more)

### Community 112 - "assets/demo-android-bridge.js"
Cohesion: 0.19
Nodes (9): allocateDedicatedRam(), cancelSync(), releaseDedicatedRam(), requestBatteryOptimizationExemption(), requestStoragePermissions(), setAutoSync(), showToast(), toggleFloatingBubble() (+1 more)

### Community 113 - "DirectMemoryGovernor"
Cohesion: 0.47
Nodes (3): DirectMemoryGovernor, android.os.SharedMemory, java.nio.ByteBuffer

### Community 114 - "demo-android-bridge.js"
Cohesion: 0.15
Nodes (15): allocateDedicatedRam(), cancelSync(), click(), init(), playTone(), releaseDedicatedRam(), requestBatteryOptimizationExemption(), requestStoragePermissions() (+7 more)

### Community 119 - "be"
Cohesion: 0.27
Nodes (5): be(), gt, l(), h(), l()

### Community 120 - "fo"
Cohesion: 0.24
Nodes (4): fo(), mo(), l(), po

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

### Community 132 - ".constructor"
Cohesion: 0.12
Nodes (8): gs, mi(), m(), y(), v(), x(), y(), ys

### Community 142 - "zt"
Cohesion: 0.24
Nodes (4): Ie(), Ne(), or, zt

### Community 151 - "mo"
Cohesion: 0.38
Nodes (3): mo(), l(), po

## Knowledge Gaps
- **133 isolated node(s):** `NativeAndroid`, `ALL_SHADERS`, `currentShader`, `rotationQueue`, `fe` (+128 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1409 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **33 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `_` connect `_` to `assets/js/webgl-backgrounds.js`, `assets/js/vendor/three.min.js`, `U`, `ar`, `W`, `tn`, `.z`, `en`, `it`, `.copy`, `ke`, `update`, `ks`, `n`, `le`, `Ce`, `q`, `fe`, `.update`, `V`, `.updateWorldMatrix`, `be`, `.rotateOnAxis`?**
  _High betweenness centrality (0.092) - this node is a cross-community bridge._
- **Why does `_` connect `_` to `js/vendor/three.min.js`, `js/webgl-backgrounds.js`, `zt`, `V`, `Ce`, `copy`, `mr`, `Lt`, `ar`, `U`, `it`, `ks`, `.update`, `tn`, `q`, `W`, `.copy`, `.z`, `le`, `xs`, `.constructor`?**
  _High betweenness centrality (0.065) - this node is a cross-community bridge._
- **Why does `ws()` connect `ws` to `Ne`, `.copy`, `Ce`, `constructor`, `.constructor`, `assets/js/vendor/three.min.js`, `yo`, `Lt`, `tn`, `e`, `vt`, `se`, `St`, `copy`, `update`, `xc`, `en`?**
  _High betweenness centrality (0.037) - this node is a cross-community bridge._
- **What connects `NativeAndroid`, `ALL_SHADERS`, `currentShader` to the rest of the system?**
  _133 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `package.json` be split into smaller, more focused modules?**
  _Cohesion score 0.1111111111111111 - nodes in this community are weakly interconnected._
- **Should `compilerOptions` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._
- **Should `assets/js/webgl-backgrounds.js` be split into smaller, more focused modules?**
  _Cohesion score 0.06253585771658061 - nodes in this community are weakly interconnected._