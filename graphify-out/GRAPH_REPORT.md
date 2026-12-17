# Graph Report - feishin-media-sync-pro-demo  (2026-12-16)

## Corpus Check
- 37 files · ~177,689 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 4886 nodes · 11116 edges · 150 communities (100 shown, 48 thin omitted)
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 720 edges (avg confidence: 0.85)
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
- copy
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
- V
- ct
- At
- V
- mr
- ws
- ml
- Lt
- sn
- yc
- WebAppInterface
- parseObject
- MediaSyncManager
- Xe
- yt
- e
- .multiplyScalar
- en
- Ce
- .constructor
- ks
- us
- vt
- pt
- copy
- MediaSyncService
- .toJSON
- wo
- bt
- pt
- yt
- le
- Ce
- .applyMatrix4
- tn
- yo
- At
- q
- ._onChangeCallback
- ct
- nc
- .update
- .update
- jt
- en
- Lt
- ._update
- .constructor
- jt
- .copy
- St
- ar
- bl
- manifest.json
- U
- Lc
- .fromJSON
- W
- ks
- q
- tn
- build_android_apk.sh
- en
- xc
- SyncStorage
- yc
- constructor
- sn
- us
- build_feishin_sync_assets.py
- app.js
- pt
- jc
- .copy
- gradlew
- .z
- .applyMatrix4
- .toJSON
- assets/demo-android-bridge.js
- DirectMemoryGovernor
- demo-android-bridge.js
- .subVectors
- yo
- le
- nc
- be
- fo
- .rotateOnAxis
- vercel.json
- manifest.json
- be
- ._update
- assets/demo-sync-ui.js
- demo-sync-ui.js
- .updateMatrix
- ec
- update
- Na
- .updateMatrix
- ._onChangeCallback
- qc
- .translateOnAxis
- ge
- Re
- ac
- qo
- an
- cn
- dn
- fn
- hn
- ln
- on
- pn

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

## Communities (150 total, 48 thin omitted)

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
Nodes (62): gt, buildStrandsPalette(), easePower2InOut(), getOptimizedDPR(), hexToRgb(), hexToRgbArr(), initAcidSquares(), initAntigravity() (+54 more)

### Community 5 - "_"
Cohesion: 0.03
Nodes (50): _, ae(), at, bs(), bt(), ce(), ct(), dt (+42 more)

### Community 6 - "assets/js/vendor/three.min.js"
Cohesion: 0.03
Nodes (62): Vr(), _allocateTargets(), an, _applyPMREM(), _blur(), br(), $c(), _cleanup() (+54 more)

### Community 7 - "js/vendor/three.min.js"
Cohesion: 0.03
Nodes (62): Vr(), _allocateTargets(), _applyPMREM(), Ba, _blur(), br(), $c(), _cleanup() (+54 more)

### Community 8 - "_"
Cohesion: 0.03
Nodes (53): _, ae(), at, bs(), bt(), ce(), ct(), dt (+45 more)

### Community 9 - "js/webgl-backgrounds.js"
Cohesion: 0.06
Nodes (62): gt, buildStrandsPalette(), easePower2InOut(), getOptimizedDPR(), hexToRgb(), hexToRgbArr(), initAcidSquares(), initAntigravity() (+54 more)

### Community 10 - "tn"
Cohesion: 0.05
Nodes (11): _a, bo, Do, dt(), $e(), is(), ms(), Qe() (+3 more)

### Community 11 - "constructor"
Cohesion: 0.07
Nodes (36): co(), constructor(), d(), u(), v(), dc, s(), y() (+28 more)

### Community 12 - "e"
Cohesion: 0.07
Nodes (21): cl, i(), hl, ic, il(), load(), oc, ol (+13 more)

### Community 13 - "vt"
Cohesion: 0.03
Nodes (7): fo(), hs, Rs, Vs, vt, Xe(), zo

### Community 14 - "se"
Cohesion: 0.04
Nodes (11): we(), as(), os(), qn, _s(), n(), se, updateMatrixWorld() (+3 more)

### Community 15 - "se"
Cohesion: 0.07
Nodes (3): Da, ia, se

### Community 17 - "U"
Cohesion: 0.05
Nodes (16): ai(), ci(), di(), fi(), gi(), hi(), ii(), li() (+8 more)

### Community 18 - "ws"
Cohesion: 0.06
Nodes (49): bi(), bs, dispose(), ds(), F(), G(), k(), V() (+41 more)

### Community 19 - "copy"
Cohesion: 0.05
Nodes (9): ri(), Aa, ai, clone(), copy(), ec, sc, ts() (+1 more)

### Community 20 - "bt"
Cohesion: 0.08
Nodes (10): bt, ei, ii, li(), parseTextures(), Ra, rt, Tt (+2 more)

### Community 21 - "ar"
Cohesion: 0.17
Nodes (3): ar, dr(), pr()

### Community 22 - "pt"
Cohesion: 0.07
Nodes (12): bi(), Fs(), _i(), pn, pt, Si(), Ti(), vi() (+4 more)

### Community 23 - "Lc"
Cohesion: 0.08
Nodes (4): bc, getInput(), getOutput(), Lc

### Community 25 - "assets/app.js"
Cohesion: 0.17
Nodes (24): ALL_SHADERS, applyShader(), bootApp(), closeShaderModal(), currentShader, fetchVpsStats(), formatBytes(), formatRelativeTime() (+16 more)

### Community 26 - "FloatingWidgetService"
Cohesion: 0.11
Nodes (10): android.annotation.SuppressLint, android.app.Service, FloatingWidgetService, Intent, Override, WakeLock, android.content.Intent, android.view.View (+2 more)

### Community 27 - "tn"
Cohesion: 0.13
Nodes (7): cs, fr(), A(), E(), m(), ns(), tn

### Community 28 - "MainActivity"
Cohesion: 0.11
Nodes (12): Intent, Override, MainActivity, android.content.BroadcastReceiver, android.os.Bundle, android.webkit.WebView, android.widget.ProgressBar, androidx.activity.result.ActivityResultLauncher (+4 more)

### Community 29 - ".z"
Cohesion: 0.07
Nodes (6): Gs(), Hs(), Os(), qs(), Rt(), Xs()

### Community 32 - "AudioPlaybackService"
Cohesion: 0.14
Nodes (11): android.app.PendingIntent, AudioPlaybackService, Intent, Override, WakeLock, android.graphics.Bitmap, android.media.AudioFocusRequest, android.media.AudioManager (+3 more)

### Community 33 - "W"
Cohesion: 0.11
Nodes (6): Ds(), it, on, St, un, W

### Community 34 - "V"
Cohesion: 0.06
Nodes (12): cr, De(), ki(), qi(), sr(), C(), et(), L() (+4 more)

### Community 35 - "ct"
Cohesion: 0.15
Nodes (3): ct(), es(), ns()

### Community 37 - "V"
Cohesion: 0.07
Nodes (5): cr, De(), ki(), qi(), V

### Community 38 - "mr"
Cohesion: 0.15
Nodes (4): kt(), mr, Ut(), yr

### Community 39 - "ws"
Cohesion: 0.06
Nodes (53): bi(), bs, dispose(), ds(), F(), G(), k(), V() (+45 more)

### Community 40 - "ml"
Cohesion: 0.06
Nodes (5): Al, el, ml, nl, Rl

### Community 41 - "Lt"
Cohesion: 0.03
Nodes (6): ze, hr(), je, lr(), Lt, n()

### Community 42 - "sn"
Cohesion: 0.06
Nodes (5): ac, on, pn, sn, Yh()

### Community 45 - "parseObject"
Cohesion: 0.06
Nodes (24): Ah, ao(), co(), eo(), fa, fh, hh, ho() (+16 more)

### Community 46 - "MediaSyncManager"
Cohesion: 0.09
Nodes (13): JSONObject, LocalMediaTrack, JSONObject, FolderStats, JSONObject, MediaSyncManager, SyncListener, UploadProgressCallback (+5 more)

### Community 47 - "Xe"
Cohesion: 0.05
Nodes (28): _a, Ah, ao(), ca, Do, eo(), fa, fh (+20 more)

### Community 49 - "e"
Cohesion: 0.07
Nodes (24): bindSkeletons(), cl, i(), hl, ic, il(), load(), oc (+16 more)

### Community 50 - ".multiplyScalar"
Cohesion: 0.04
Nodes (9): as(), S(), A(), ht(), Ll, Ne, re, rh (+1 more)

### Community 51 - "en"
Cohesion: 0.07
Nodes (12): ca, ci, v(), en, Ga, mn, i(), Pa (+4 more)

### Community 52 - "Ce"
Cohesion: 0.10
Nodes (5): Ee(), Te(), xe(), Ce, sh

### Community 53 - ".constructor"
Cohesion: 0.05
Nodes (13): fs, gs, $l, la, v(), parseObject(), qr(), ta (+5 more)

### Community 54 - "ks"
Cohesion: 0.10
Nodes (3): ge(), ks, me()

### Community 55 - "us"
Cohesion: 0.05
Nodes (11): ai, cs, hs, Jl, kl, Kn, Ql, us() (+3 more)

### Community 58 - "copy"
Cohesion: 0.05
Nodes (8): copy(), Ea(), S(), A(), ht(), Ne, re, setFromCamera()

### Community 59 - "MediaSyncService"
Cohesion: 0.13
Nodes (10): android.app.Notification, android.app.NotificationManager, CustomFileObserver, Intent, Override, MediaSyncService, android.database.ContentObserver, android.os.FileObserver (+2 more)

### Community 60 - ".toJSON"
Cohesion: 0.05
Nodes (8): r(), dl, go, la, oi(), r(), tc, xs

### Community 62 - "bt"
Cohesion: 0.09
Nodes (9): bt, ei, ii, li(), parseTextures(), Ra, rt, Tt (+1 more)

### Community 66 - "Ce"
Cohesion: 0.13
Nodes (3): Re(), Ce, sh

### Community 67 - ".applyMatrix4"
Cohesion: 0.08
Nodes (4): ri(), Ga, ls(), wh()

### Community 68 - "tn"
Cohesion: 0.05
Nodes (9): bo, dt(), $e(), is(), ms(), Qe(), ss(), tn (+1 more)

### Community 71 - "q"
Cohesion: 0.09
Nodes (6): As(), en, p(), gr, q, sn

### Community 73 - "ct"
Cohesion: 0.08
Nodes (6): ct(), es(), ns(), i(), qc, yn()

### Community 75 - ".update"
Cohesion: 0.12
Nodes (5): cs, Fs(), is, rr, Ys()

### Community 76 - ".update"
Cohesion: 0.08
Nodes (7): br, is, K, kr, nr, rr, zr

### Community 78 - "en"
Cohesion: 0.11
Nodes (7): ci, en, pi(), p(), Si(), ti, Xn()

### Community 80 - "._update"
Cohesion: 0.14
Nodes (3): jo, wo, xo

### Community 81 - ".constructor"
Cohesion: 0.04
Nodes (7): Aa, clone(), Ll, ml, nl, Rl, sc

### Community 83 - ".copy"
Cohesion: 0.06
Nodes (13): er, v(), he(), ji(), ke, Lt, Ot, j() (+5 more)

### Community 85 - "ar"
Cohesion: 0.09
Nodes (7): ar, dr(), kt(), mr, pr(), Ut(), yr

### Community 86 - "bl"
Cohesion: 0.12
Nodes (3): bl, fl, gl

### Community 87 - "manifest.json"
Cohesion: 0.20
Nodes (9): background_color, description, display, icons, name, orientation, short_name, start_url (+1 more)

### Community 88 - "U"
Cohesion: 0.05
Nodes (14): ai(), ci(), di(), gi(), hi(), ii(), li(), mi() (+6 more)

### Community 89 - "Lc"
Cohesion: 0.08
Nodes (4): bc, getInput(), getOutput(), Lc

### Community 90 - ".fromJSON"
Cohesion: 0.05
Nodes (16): bind(), bindSkeletons(), n(), fl, getValue(), gl, mo(), l() (+8 more)

### Community 91 - "W"
Cohesion: 0.11
Nodes (6): Ds(), it, on, St, un, W

### Community 92 - "ks"
Cohesion: 0.10
Nodes (3): ge(), ks, me()

### Community 93 - "q"
Cohesion: 0.08
Nodes (9): As(), br, p(), gr, K, kr, nr, q (+1 more)

### Community 94 - "tn"
Cohesion: 0.15
Nodes (6): fr(), A(), E(), m(), ns(), tn

### Community 95 - "build_android_apk.sh"
Cohesion: 0.33
Nodes (5): ANDROID_HOME, BUILD_TOOLS, JAVA_HOME, PATH, build_android_apk.sh script

### Community 98 - "SyncStorage"
Cohesion: 0.11
Nodes (5): SyncStorage, android.content.Context, android.content.SharedPreferences, JSONArray, org.json.JSONArray

### Community 100 - "constructor"
Cohesion: 0.09
Nodes (31): constructor(), d(), u(), dc, y(), t(), gi(), l() (+23 more)

### Community 101 - "sn"
Cohesion: 0.07
Nodes (3): sn, un, Yh()

### Community 102 - "us"
Cohesion: 0.05
Nodes (12): cs, Jl, kl, Kn, _s(), n(), updateMatrixWorld(), us() (+4 more)

### Community 103 - "build_feishin_sync_assets.py"
Cohesion: 0.70
Nodes (4): build_masters(), create_arrow(), export_all(), render_svg_to_png()

### Community 104 - "app.js"
Cohesion: 0.17
Nodes (24): ALL_SHADERS, applyShader(), bootApp(), closeShaderModal(), currentShader, fetchVpsStats(), formatBytes(), formatRelativeTime() (+16 more)

### Community 105 - "pt"
Cohesion: 0.09
Nodes (8): bi(), _i(), pn, pt, Si(), Ti(), vi(), zi()

### Community 107 - ".copy"
Cohesion: 0.04
Nodes (26): er, v(), he(), Ie(), ji(), ke, Lt, Ne() (+18 more)

### Community 108 - "gradlew"
Cohesion: 0.83
Nodes (3): gradlew script, die(), warn()

### Community 109 - ".z"
Cohesion: 0.08
Nodes (4): Gs(), Hs(), qs(), Xs()

### Community 110 - ".applyMatrix4"
Cohesion: 0.07
Nodes (6): Se(), we(), Ys(), Ea(), jn(), qn

### Community 111 - ".toJSON"
Cohesion: 0.04
Nodes (13): Al, r(), Da, n(), dl, el, ia, oi() (+5 more)

### Community 112 - "assets/demo-android-bridge.js"
Cohesion: 0.19
Nodes (9): allocateDedicatedRam(), cancelSync(), releaseDedicatedRam(), requestBatteryOptimizationExemption(), requestStoragePermissions(), setAutoSync(), showToast(), toggleFloatingBubble() (+1 more)

### Community 113 - "DirectMemoryGovernor"
Cohesion: 0.47
Nodes (3): DirectMemoryGovernor, android.os.SharedMemory, java.nio.ByteBuffer

### Community 114 - "demo-android-bridge.js"
Cohesion: 0.15
Nodes (15): allocateDedicatedRam(), cancelSync(), click(), init(), playTone(), releaseDedicatedRam(), requestBatteryOptimizationExemption(), requestStoragePermissions() (+7 more)

### Community 115 - ".subVectors"
Cohesion: 0.20
Nodes (3): ze, je, jn()

### Community 118 - "nc"
Cohesion: 0.13
Nodes (3): bind(), getValue(), nc

### Community 119 - "be"
Cohesion: 0.12
Nodes (10): be(), Ie(), Ne(), nn(), or, rn, l(), h() (+2 more)

### Community 120 - "fo"
Cohesion: 0.24
Nodes (4): fo(), mo(), l(), po

### Community 124 - "vercel.json"
Cohesion: 0.20
Nodes (9): buildCommand, cleanUrls, framework, headers, installCommand, outputDirectory, rewrites, $schema (+1 more)

### Community 125 - "manifest.json"
Cohesion: 0.20
Nodes (9): background_color, description, display, icons, name, orientation, short_name, start_url (+1 more)

### Community 126 - "be"
Cohesion: 0.18
Nodes (7): be(), rn, l(), Se(), ve, h(), l()

### Community 128 - "assets/demo-sync-ui.js"
Cohesion: 0.36
Nodes (6): checkApkPrompt(), closeApkModal(), createApkModal(), createSplashScreen(), exitSplash(), openApkModal()

### Community 129 - "demo-sync-ui.js"
Cohesion: 0.36
Nodes (6): checkApkPrompt(), closeApkModal(), createApkModal(), createSplashScreen(), exitSplash(), openApkModal()

### Community 132 - "update"
Cohesion: 0.09
Nodes (15): fi(), fs, gs, Mh, y(), pi(), p(), V() (+7 more)

### Community 133 - "Na"
Cohesion: 0.18
Nodes (5): Ba, Ko, Na, _o, to()

## Knowledge Gaps
- **133 isolated node(s):** `NativeAndroid`, `ALL_SHADERS`, `currentShader`, `rotationQueue`, `fe` (+128 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1409 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **48 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `_` connect `_` to `assets/js/webgl-backgrounds.js`, `assets/js/vendor/three.min.js`, `.translateOnAxis`, `U`, `copy`, `ar`, `pt`, `tn`, `.z`, `W`, `V`, `mr`, `Lt`, `ks`, `le`, `Ce`, `q`, `._onChangeCallback`, `.update`, `.copy`, `.applyMatrix4`, `be`, `.rotateOnAxis`?**
  _High betweenness centrality (0.092) - this node is a cross-community bridge._
- **Why does `_` connect `_` to `._onChangeCallback`, `js/vendor/three.min.js`, `js/webgl-backgrounds.js`, `Re`, `se`, `V`, `Ce`, `.applyMatrix4`, `.update`, `ar`, `U`, `W`, `ks`, `q`, `tn`, `en`, `pt`, `.copy`, `.z`, `.subVectors`, `le`, `be`?**
  _High betweenness centrality (0.065) - this node is a cross-community bridge._
- **Why does `ws()` connect `ws` to `update`, `assets/js/vendor/three.min.js`, `tn`, `vt`, `se`, `St`, `copy`, `xc`, `V`, `Lt`, `.multiplyScalar`, `en`, `.toJSON`, `bt`, `Ce`, `yo`, `.copy`, `.fromJSON`, `constructor`, `us`, `.applyMatrix4`?**
  _High betweenness centrality (0.037) - this node is a cross-community bridge._
- **What connects `NativeAndroid`, `ALL_SHADERS`, `currentShader` to the rest of the system?**
  _133 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `package.json` be split into smaller, more focused modules?**
  _Cohesion score 0.1111111111111111 - nodes in this community are weakly interconnected._
- **Should `compilerOptions` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._
- **Should `assets/js/webgl-backgrounds.js` be split into smaller, more focused modules?**
  _Cohesion score 0.060191518467852256 - nodes in this community are weakly interconnected._