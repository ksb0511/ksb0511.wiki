
# 딥링크 스터디

## 딥링크

앱을 실행시켜 특정 페이지에 도달할 수 있는 링크

- {scheme}://{host_path}

             

## 딥링크 방식 3가지

1. URI Scheme 방식 : 앱에 URI scheme 값을 등록하여 딥링크 사용
    
    → 한계점
    
    - 앱 스킴 값의 중복
    - 자신이 적용한 스킴값이 다른 앱은 사용하지 않는 고유값인지 확인할 수 있는 방법이 없고, 다른 앱이 자신의 스킴값을 사용한다 할지라도 이를 방지할 방법이 없음
    - 앱이 설치되지 않은 경우 : 대비책이 없어 에러 페이지가 나타남
    
    → ex) carrotins://link
    
2. 앱링크 : Android 제공 - 도메인 주소를 이용한 딥링크 사용 ( Android 6.0 부터 사용 가능)
    
    → url scheme으로 http 또는 https를 사용
    
3. 유니버셜 링크 : iOS 제공 - 도메인 주소를 이용한 딥링크 사용

## 딥링크 종류 (발전과정)

1. Direct Deep Link
    - 앱을 실행시켜 특정 페이지에 도달할 수 있도록 하는 일반적인 딥링크
    - 앱 설치 경우, 앱 내 특정 페이지로 이동하는 것이 가능
    - 앱 미설치의 경우, 스토어에서 앱을 설치하는 과정에서 모바일 딥링크가 유실 ← 다이렉트 딥링크의 한계점
2. Deferred Deep Link
    - Direct Deep Link의 한계점 보완
    - 앱 설치의 경우 기존과 동일
    - 앱 미설치의 경우, 앱을 설치하고 실행할 때 해당 정보가 유실되지 않아 앱 내 특정페이지로 이동이 가능
        
        → 유저가 앱을 설치하고 실행하기까지 기다렸다가 딥링크를 실행해주는 기술
        
    - 그러나, 이슈(한계점) 존재 ← 각각의 OS 별로 딥링크를 구현해야함
3. One Link (Dynamic Deep Link)
    - Firebase에서는 Dynamic Link, Appsflyer에서는 One Link로 명칭
    - 단 하나의 URL로 AOS/iOS 모두 각각의 OS에 맞게 자동으로 앱 내 특정페이지로 이동할 수 있음

## 앱스플라이어 딥링크 Flow

1. Android는 AndroidManifest.xml에 intent data를 기반으로 앱을 연다.
2. 앱이 열리면서 AppsFlyer SDK가 실행되고 UDL API를 기반으로 AppsFlyer 서버에서 OneLink 데이터를 검색한다.
3. 리스너 호출 (DeepLinkingListener)
4. 딥링크 Status가 FOUND로 유효한 상태일 경우 deep_link_value 및 deep_link_sub1 매개 변수 전달 (key:value 형태)

## 소스코드

```kotlin
<activity
            android:name=".activity.MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
            </intent-filter>
        </activity>
```

```kotlin
// 앱 구동 시 가장 처음 열리는 액티비티

private fun appsflyerDeepLink(){
	// Retrieve an AppsFlyerLib instance
        val appsflyer : AppsFlyerLib = AppsFlyerLib.getInstance()
        
	// Create and subscribe the DeepLinkListener
        appsflyer.subscribeForDeepLink { // it:DeepLinkResult
            when (it.status) {
                DeepLinkResult.Status.FOUND -> {
                    val deepLinkObj: DeepLink = it.deepLink

                    try {
                        deepLinkValue = deepLinkObj.deepLinkValue.toString()
                        if(deepLinkValue[0]!='/')
                            throw java.lang.Exception()
                        
                        Log.d(LOG_TAG, "The DeepLink will route to : $deepLinkValue")
                    } catch (e:Exception) {
                        Log.d(LOG_TAG, "Custom param name was not found in DeepLink data")
                        deepLinkValue =""
                    }
                }
                DeepLinkResult.Status.NOT_FOUND -> {
                    Log.d(LOG_TAG, "Deep link not found")
		    deepLinkValue =""
                }
                else -> {
                    val dlError : DeepLinkResult.Error = it.error // Error Reporting
                    Log.d(LOG_TAG, "There was an error getting Deep Link Data $dlError")
                }
            }
        }
}
```