# Graph Report - feishin-media-sync-pro-demo  (2026-12-14)

## Corpus Check
- 37 files · ~177,650 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 4887 nodes · 11117 edges · 164 communities (106 shown, 56 thin omitted)
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 719 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `05cbb00d`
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
- se
- St
- U
- ws
- copy
- bt
- ar
- W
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
- it
- sr
- ct
- At
- .copy
- ke
- ds
- nl
- Lt
- sn
- yc
- WebAppInterface
- ya
- MediaSyncManager
- ml
- yt
- load
- .multiplyScalar
- .applyMatrix4
- Ce
- .fromJSON
- ks
- us
- vt
- pt
- copy
- MediaSyncService
- en
- wo
- .update
- pt
- ml
- le
- Ce
- update
- tn
- yo
- At
- en
- mr
- .constructor
- nc
- .normalize
- q
- zl
- en
- Lt
- wo
- nl
- jt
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
- .toJSON
- assets/demo-android-bridge.js
- DirectMemoryGovernor
- demo-android-bridge.js
- qc
- yo
- le
- nc
- pl
- .rotateOnAxis
- _o
- vercel.json
- manifest.json
- fl
- .copy
- assets/demo-sync-ui.js
- demo-sync-ui.js
- fl
- .equals
- .dispatchEvent
- ol
- .apply
- fe
- ct
- kl
- gt
- pi
- .fromJSON
- qo
- zt
- .updateProjectionMatrix
- Rl
- .setHSL
- Ll
- el
- ge
- ge
- pl
- .triangulateShape
- ic
- vl
- ss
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

## Communities (164 total, 56 thin omitted)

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
Nodes (52): Vr(), _allocateTargets(), _applyPMREM(), _blur(), $c(), _cleanup(), compileCubemapShader(), compileEquirectangularShader() (+44 more)

### Community 7 - "js/vendor/three.min.js"
Cohesion: 0.02
Nodes (81): Vr(), _a, Ah, ao(), _applyPMREM(), Ba, _blur(), $c() (+73 more)

### Community 8 - "_"
Cohesion: 0.03
Nodes (51): _, ae(), at, bs(), bt(), ce(), ct(), dt (+43 more)

### Community 9 - "js/webgl-backgrounds.js"
Cohesion: 0.06
Nodes (61): buildStrandsPalette(), easePower2InOut(), getOptimizedDPR(), hexToRgb(), hexToRgbArr(), initAcidSquares(), initAntigravity(), initAurora() (+53 more)

### Community 10 - "tn"
Cohesion: 0.04
Nodes (12): _a, bo, Do, dt(), $e(), is(), ms(), Qe() (+4 more)

### Community 11 - "ws"
Cohesion: 0.05
Nodes (59): ze, br(), bs, constructor(), d(), u(), i(), dispose() (+51 more)

### Community 12 - "e"
Cohesion: 0.07
Nodes (21): cl, hl, ic, il(), load(), oc, ol, or() (+13 more)

### Community 13 - "vt"
Cohesion: 0.04
Nodes (6): cs, fo(), hs, vt, Xe(), zo

### Community 14 - "se"
Cohesion: 0.03
Nodes (9): as(), Da, ia, is(), la, oi(), os(), se (+1 more)

### Community 15 - "se"
Cohesion: 0.03
Nodes (7): we(), as(), ia, la, os(), se, yt

### Community 17 - "U"
Cohesion: 0.05
Nodes (16): ai(), ci(), di(), fi(), gi(), hi(), ii(), li() (+8 more)

### Community 18 - "ws"
Cohesion: 0.07
Nodes (45): bi(), bs, dispose(), ds(), F(), G(), k(), V() (+37 more)

### Community 19 - "copy"
Cohesion: 0.05
Nodes (7): Ys(), Aa, clone(), copy(), dl, ec, A()

### Community 20 - "bt"
Cohesion: 0.07
Nodes (9): bt, ei, ii, li(), parseTextures(), Ra, rt, Tt (+1 more)

### Community 21 - "ar"
Cohesion: 0.16
Nodes (3): ar, dr(), pr()

### Community 22 - "W"
Cohesion: 0.05
Nodes (21): be(), bi(), gt, _i(), nn(), on, pn, pt (+13 more)

### Community 23 - "Lc"
Cohesion: 0.08
Nodes (4): bc, getInput(), getOutput(), Lc

### Community 25 - "assets/app.js"
Cohesion: 0.17
Nodes (24): ALL_SHADERS, applyShader(), bootApp(), closeShaderModal(), currentShader, fetchVpsStats(), formatBytes(), formatRelativeTime() (+16 more)

### Community 26 - "FloatingWidgetService"
Cohesion: 0.11
Nodes (10): android.annotation.SuppressLint, android.app.Service, FloatingWidgetService, Intent, Override, WakeLock, android.content.Intent, android.view.View (+2 more)

### Community 28 - "MainActivity"
Cohesion: 0.10
Nodes (12): Intent, Override, MainActivity, android.content.BroadcastReceiver, android.os.Bundle, android.webkit.WebView, android.widget.ProgressBar, androidx.activity.result.ActivityResultLauncher (+4 more)

### Community 29 - ".z"
Cohesion: 0.07
Nodes (6): Gs(), Hs(), Os(), qs(), Rt(), Xs()

### Community 30 - "ls"
Cohesion: 0.10
Nodes (4): Ga, ls(), setFromCamera(), wh()

### Community 32 - "AudioPlaybackService"
Cohesion: 0.14
Nodes (11): android.app.PendingIntent, AudioPlaybackService, Intent, Override, WakeLock, android.graphics.Bitmap, android.media.AudioFocusRequest, android.media.AudioManager (+3 more)

### Community 33 - "it"
Cohesion: 0.15
Nodes (3): Ds(), it, St

### Community 34 - "sr"
Cohesion: 0.08
Nodes (12): cr, Fs(), ki(), sr(), C(), et(), j(), L() (+4 more)

### Community 35 - "ct"
Cohesion: 0.08
Nodes (5): ct(), es(), ns(), qc, Mt()

### Community 36 - "At"
Cohesion: 0.07
Nodes (3): pe, At, fe

### Community 37 - ".copy"
Cohesion: 0.05
Nodes (17): cr, er, he(), ke, ki(), Lt, Ot, sr() (+9 more)

### Community 38 - "ke"
Cohesion: 0.08
Nodes (13): er, fr(), A(), E(), m(), v(), Ie(), ke (+5 more)

### Community 39 - "ds"
Cohesion: 0.15
Nodes (23): ds(), F(), G(), k(), V(), z(), s(), F() (+15 more)

### Community 41 - "Lt"
Cohesion: 0.04
Nodes (7): ze, hr(), je, jn(), lr(), Lt, n()

### Community 42 - "sn"
Cohesion: 0.04
Nodes (12): ac, an, cn, dn, fn, hn, ln, on (+4 more)

### Community 45 - "ya"
Cohesion: 0.05
Nodes (27): Ah, ao(), Ba, co(), eo(), fh, go, hh (+19 more)

### Community 46 - "MediaSyncManager"
Cohesion: 0.08
Nodes (13): JSONObject, LocalMediaTrack, JSONObject, FolderStats, JSONObject, MediaSyncManager, SyncListener, UploadProgressCallback (+5 more)

### Community 47 - "ml"
Cohesion: 0.10
Nodes (3): dl, ml, Rl

### Community 49 - "load"
Cohesion: 0.16
Nodes (8): bindSkeletons(), cl, load(), parse(), parseAnimations(), parseSkeletons(), pc, rc

### Community 50 - ".multiplyScalar"
Cohesion: 0.04
Nodes (5): S(), ht(), Ne, re, rh

### Community 51 - ".applyMatrix4"
Cohesion: 0.06
Nodes (7): ri(), ai, Ea(), qn, _s(), n(), updateMatrixWorld()

### Community 52 - "Ce"
Cohesion: 0.04
Nodes (18): _e(), Re(), Ce, ci, gn(), o(), pi(), p() (+10 more)

### Community 53 - ".fromJSON"
Cohesion: 0.12
Nodes (4): Al, n(), parseShapes(), zl

### Community 54 - "ks"
Cohesion: 0.10
Nodes (3): ge(), ks, me()

### Community 55 - "us"
Cohesion: 0.06
Nodes (10): fs, hs, Jl, kl, Kn, Ql, us(), w() (+2 more)

### Community 58 - "copy"
Cohesion: 0.05
Nodes (11): ai, bo, clone(), copy(), ec, jn(), Rs, sc (+3 more)

### Community 59 - "MediaSyncService"
Cohesion: 0.13
Nodes (10): android.app.Notification, android.app.NotificationManager, CustomFileObserver, Intent, Override, MediaSyncService, android.database.ContentObserver, android.os.FileObserver (+2 more)

### Community 60 - "en"
Cohesion: 0.07
Nodes (11): ca, ci, Da, v(), en, mn, mo(), Pa (+3 more)

### Community 61 - "wo"
Cohesion: 0.18
Nodes (3): jo, wo, xo

### Community 62 - ".update"
Cohesion: 0.19
Nodes (3): cs, is, rr

### Community 63 - "pt"
Cohesion: 0.04
Nodes (5): eh, jt(), Mh, pt(), Dt()

### Community 66 - "Ce"
Cohesion: 0.05
Nodes (12): Ee(), Te(), xe(), Ce, fa, $l, parseObject(), sh (+4 more)

### Community 67 - "update"
Cohesion: 0.07
Nodes (8): ri(), Ea(), ls(), setFromCamera(), update(), M(), wh(), b()

### Community 68 - "tn"
Cohesion: 0.07
Nodes (3): $e(), Ke(), tn

### Community 72 - "mr"
Cohesion: 0.15
Nodes (4): kt(), mr, Ut(), yr

### Community 73 - ".constructor"
Cohesion: 0.05
Nodes (21): Aa, _allocateTargets(), bt, ei, Et, gs, ii, y() (+13 more)

### Community 75 - ".normalize"
Cohesion: 0.10
Nodes (8): v(), kt(), mr, tr, R(), Ut(), we(), yr

### Community 76 - "q"
Cohesion: 0.07
Nodes (9): As(), br, p(), gr, K, kr, nr, q (+1 more)

### Community 78 - "en"
Cohesion: 0.11
Nodes (8): ca, v(), en, Ga, mn, i(), Pa, yn()

### Community 79 - "Lt"
Cohesion: 0.03
Nodes (8): S(), A(), ht(), Lt, Ne, re, rh, setDirection()

### Community 80 - "wo"
Cohesion: 0.18
Nodes (3): jo, wo, xo

### Community 81 - "nl"
Cohesion: 0.10
Nodes (3): il(), Ll, nl

### Community 83 - "V"
Cohesion: 0.08
Nodes (4): De(), ji(), qi(), V

### Community 85 - "ar"
Cohesion: 0.16
Nodes (3): ar, dr(), pr()

### Community 87 - "manifest.json"
Cohesion: 0.20
Nodes (9): background_color, description, display, icons, name, orientation, short_name, start_url (+1 more)

### Community 88 - "U"
Cohesion: 0.05
Nodes (16): ai(), ci(), di(), fi(), gi(), hi(), ii(), li() (+8 more)

### Community 89 - "Lc"
Cohesion: 0.08
Nodes (4): bc, getInput(), getOutput(), Lc

### Community 91 - "W"
Cohesion: 0.10
Nodes (7): Ds(), it, on, St, ui(), un, W

### Community 92 - "ks"
Cohesion: 0.10
Nodes (3): ge(), ks, me()

### Community 93 - "be"
Cohesion: 0.07
Nodes (12): be(), br, gt, K, kr, nn(), nr, rn (+4 more)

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
Cohesion: 0.13
Nodes (5): SyncStorage, android.content.Context, android.content.SharedPreferences, JSONArray, org.json.JSONArray

### Community 100 - "constructor"
Cohesion: 0.06
Nodes (48): br(), r(), constructor(), d(), u(), dc, i(), s() (+40 more)

### Community 103 - "build_feishin_sync_assets.py"
Cohesion: 0.70
Nodes (4): build_masters(), create_arrow(), export_all(), render_svg_to_png()

### Community 104 - "app.js"
Cohesion: 0.17
Nodes (24): ALL_SHADERS, applyShader(), bootApp(), closeShaderModal(), currentShader, fetchVpsStats(), formatBytes(), formatRelativeTime() (+16 more)

### Community 105 - "pt"
Cohesion: 0.08
Nodes (10): bi(), _i(), pn, pt, Se(), Si(), Ti(), vi() (+2 more)

### Community 107 - "V"
Cohesion: 0.09
Nodes (4): De(), ji(), qi(), V

### Community 108 - "gradlew"
Cohesion: 0.83
Nodes (3): gradlew script, die(), warn()

### Community 109 - ".z"
Cohesion: 0.08
Nodes (4): Gs(), Hs(), qs(), Xs()

### Community 110 - ".update"
Cohesion: 0.12
Nodes (5): cs, Fs(), is, rr, Ys()

### Community 111 - ".toJSON"
Cohesion: 0.10
Nodes (4): ac, r(), el, tc

### Community 112 - "assets/demo-android-bridge.js"
Cohesion: 0.19
Nodes (9): allocateDedicatedRam(), cancelSync(), releaseDedicatedRam(), requestBatteryOptimizationExemption(), requestStoragePermissions(), setAutoSync(), showToast(), toggleFloatingBubble() (+1 more)

### Community 113 - "DirectMemoryGovernor"
Cohesion: 0.47
Nodes (3): DirectMemoryGovernor, android.os.SharedMemory, java.nio.ByteBuffer

### Community 114 - "demo-android-bridge.js"
Cohesion: 0.15
Nodes (15): allocateDedicatedRam(), cancelSync(), click(), init(), playTone(), releaseDedicatedRam(), requestBatteryOptimizationExemption(), requestStoragePermissions() (+7 more)

### Community 118 - "nc"
Cohesion: 0.11
Nodes (5): bind(), getValue(), nc, setValue(), uh()

### Community 120 - ".rotateOnAxis"
Cohesion: 0.17
Nodes (3): Ee(), Te(), xe()

### Community 124 - "vercel.json"
Cohesion: 0.20
Nodes (9): buildCommand, cleanUrls, framework, headers, installCommand, outputDirectory, rewrites, $schema (+1 more)

### Community 125 - "manifest.json"
Cohesion: 0.20
Nodes (9): background_color, description, display, icons, name, orientation, short_name, start_url (+1 more)

### Community 127 - ".copy"
Cohesion: 0.15
Nodes (5): he(), Lt, Ot, ur(), ye()

### Community 128 - "assets/demo-sync-ui.js"
Cohesion: 0.36
Nodes (6): checkApkPrompt(), closeApkModal(), createApkModal(), createSplashScreen(), exitSplash(), openApkModal()

### Community 129 - "demo-sync-ui.js"
Cohesion: 0.36
Nodes (6): checkApkPrompt(), closeApkModal(), createApkModal(), createSplashScreen(), exitSplash(), openApkModal()

### Community 131 - ".equals"
Cohesion: 0.14
Nodes (3): mo(), l(), po

### Community 132 - ".dispatchEvent"
Cohesion: 0.15
Nodes (4): Re(), gs, v(), ys

### Community 133 - "ol"
Cohesion: 0.11
Nodes (7): oc, ol, parseGeometries(), setTexturePath(), uc, ul, vc

### Community 134 - ".apply"
Cohesion: 0.14
Nodes (7): bind(), bindSkeletons(), getValue(), parseSkeletons(), pc, setValue(), uh()

### Community 136 - "ct"
Cohesion: 0.16
Nodes (3): ct(), es(), ns()

### Community 137 - "kl"
Cohesion: 0.15
Nodes (3): kl, Ql, Yl

### Community 138 - "gt"
Cohesion: 0.16
Nodes (10): j(), bi(), fi(), li(), ms(), K(), Q(), Y() (+2 more)

### Community 139 - "pi"
Cohesion: 0.20
Nodes (7): ni, i(), pi(), p(), Xn(), yi(), yn()

### Community 142 - "zt"
Cohesion: 0.24
Nodes (4): Ie(), Ne(), or, zt

### Community 145 - ".setHSL"
Cohesion: 0.33
Nodes (3): dt(), Qe(), ut()

## Knowledge Gaps
- **133 isolated node(s):** `NativeAndroid`, `ALL_SHADERS`, `currentShader`, `rotationQueue`, `fe` (+128 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1409 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **56 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `_` connect `_` to `.dispatchEvent`, `assets/js/webgl-backgrounds.js`, `assets/js/vendor/three.min.js`, `se`, `U`, `copy`, `ar`, `W`, `tn`, `.z`, `it`, `sr`, `At`, `ke`, `Lt`, `.applyMatrix4`, `ks`, `.update`, `le`, `Ce`, `en`, `mr`, `q`, `V`, `.copy`?**
  _High betweenness centrality (0.092) - this node is a cross-community bridge._
- **Why does `_` connect `_` to `fe`, `js/vendor/three.min.js`, `js/webgl-backgrounds.js`, `ws`, `zt`, `.copy`, `Ce`, `update`, `.normalize`, `ar`, `U`, `W`, `ks`, `be`, `tn`, `q`, `pt`, `V`, `.z`, `.update`, `le`, `.rotateOnAxis`?**
  _High betweenness centrality (0.064) - this node is a cross-community bridge._
- **Why does `ws()` connect `ws` to `.dispatchEvent`, `assets/js/vendor/three.min.js`, `.apply`, `tn`, `pi`, `vt`, `se`, `St`, `copy`, `bt`, `xc`, `sr`, `ct`, `ke`, `Lt`, `.multiplyScalar`, `.applyMatrix4`, `en`, `Ce`, `yo`, `constructor`?**
  _High betweenness centrality (0.037) - this node is a cross-community bridge._
- **What connects `NativeAndroid`, `ALL_SHADERS`, `currentShader` to the rest of the system?**
  _133 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `package.json` be split into smaller, more focused modules?**
  _Cohesion score 0.1111111111111111 - nodes in this community are weakly interconnected._
- **Should `compilerOptions` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._
- **Should `assets/js/webgl-backgrounds.js` be split into smaller, more focused modules?**
  _Cohesion score 0.06253585771658061 - nodes in this community are weakly interconnected._