KUKU SMART — ANDROID PROJECT (v1.0)

HII NI NINI?
Huu ni mradi wa Android unaofunga prototype yetu ya KUKU SMART ndani ya app ya Android (WebView).
Unatumia HTML iliyopo kwenye app/src/main/assets/index.html.

JINSI YA KUPATA APK KWA SIMU + GITHUB

1. Pakua ZIP hii na uifungue (Extract) kwenye simu.
2. Fungua github.com kwenye Chrome na ingia kwenye akaunti yako.
3. Tengeneza repository mpya, jina: kuku-smart
4. Pakia mafaili na folda zote za mradi huu kwenye repository (hakikisha .github/workflows/build-apk.yml imepakia).
5. Fungua tab ya Actions kwenye repository.
6. Chagua "Build KUKU SMART APK" kisha bonyeza Run workflow kama haijaanza yenyewe.
7. Subiri workflow iwe kijani (successful).
8. Fungua build iliyokamilika, sehemu ya Artifacts, pakua KUKU-SMART-debug-APK.
9. Extract APK kwenye simu, kisha install. Android inaweza kukuuliza uruhusu install kutoka chanzo hicho.

MUHIMU
- Hii ni debug APK ya majaribio, si release iliyosainiwa kwa Play Store.
- App na kumbukumbu zake zinafanya kazi offline kwenye kifaa.
- Ruhusa ya INTERNET imewekwa kwa ajili ya huduma za baadaye; Firebase/cloud sync bado HAIJAUNGANISHWA.
- Ratiba rasmi za chanjo/tiba hazijawekwa kwa sababu zinahitaji uthibitisho wa mtaalamu wa mifugo na mazingira ya eneo.
- Hifadhi data muhimu kabla ya kufuta app; localStorage inaweza kufutika app ikiondolewa.
- Hakuna akaunti wala usawazishaji wa vifaa vingi katika toleo hili.

MUUNDO
app/src/main/assets/index.html  -> UI ya app
app/src/main/java/.../MainActivity.java -> Android WebView
.github/workflows/build-apk.yml -> GitHub Actions ya kujenga APK
