# 개요

HTML5는 정보를 링크해서 보여주기 위한 태그 문법 이외에 자바스크립트로 동작하는 API들을 포함하여 웹 자체의 기능을 확장하였다.
추가된 API들을 살펴보면 마치 웹을 모바일 앱처럼 만들고자 하는 것으로 보인다.

HTML5 API는 다음과 같다.

- Video, Audio
- Canvas
- Form
- Drag & Drop
- Geo Location
- Web Storage
- IndexedDB
- File
- Communication
- Web Worker

현재 HTML5 게임을 만드는 데 활용하고 있는 Phaser 엔진은 내부적로 Audio와 Canvas 기능을 사용하고 있다.

# Video

## 개요

웹 페이지에서 비디오를 재생하는 기능 

## 사용 예시 

```xml
<video src="../video/big_buck_bunny.webm"
    width="640" height="360"
    controls="controls"
    loop="loop"
    autoplay="autoplay"
    poster="../images/virus.png"
    preload="auto">
    당신의 브라우저는 HTML5의 video 태그를 지원하지 않습니다.
</video>
```
현재 HTML5의 video 태그는 표준화된 코덱이 없다. 
MP4는 모든 브라우저에서 지원되고 WebM과 Ogg는 사파리, IE에서는 지원되지 않는다.
코덱 문제를 해결하기 위해서는 video 태그 안에 다른 코덱을 사용해서 인코딩한 src를 추가하면 된다.
그러면 자동으로 브라우저에서 재생할 수 있는 src를 선택해서 재생한다.

video 태그는 *HTMLMediaElement* API를 사용해서 컨트롤할 수 있다.
이 API를 통해 비디오 재생을 컨트롤 하거나, 비디오 플레이어의 UI를 직접 만들 수도 있다.

## 게임에서의 활용

예전 웹 게임의 경우 오프닝이나 엔딩 영상을 Youtube를 이용해 재생새키는 경우가 종종 있었다.
다이노볼즈에서도 유튜브를 이용한 영상 삽입을 시도했었지만 Facebook의 정책으로 실패했다. (iframe 사용 불가)
만약 video 태그를 사용해 영상을 재생하고 video API로 컨트롤들을 보이지 않게 커스터마이징 한다면 동영상으로 인게임 연출을 할 수도 있을 것이다.

예시에서는 서버에서 파일을 전부 로드한 후 재생하는 기능만을 소개하고 있지만, [MediaSource API](https://developers.google.com/web/updates/2011/11/Stream-video-using-the-MediaSource-API) 를 사용할 경우 비디오 스트리밍도 할 수 있다.


# Drag & Drop

## 개요

웹 문서 상의 Element를 Drag & Drop 할 수 있도록 지정
로컬 컴퓨터의 파일을 브라우저로 드래그 & 드롭 했을 때 사용되는 API 이다.

HTML 태그에서 draggable 속성을 true로 설정하면 해당 요소는 드래그할 수 있게 된다.

이후 해당 요소에 `dragstart`, `drag`, `dragenter`, `dragover`, `dragleave`, `drop`, `dragend`와 같은 이벤트를 등록하여 드래그 이벤트에 따른 동작을 설정한다.

이때 `DataTransfer` 객체가 드래그 이벤트를 통해 전파되는데 이 객체는 드래그 소스에서 드롭 목적지로 전달될 데이터를 보관하는 역할을 한다.

## 사용 예시

태그 설정

```xml
<img src="../images/beer.png" draggable="true">
```

이벤트 등록 및 API 사용

```javascript
var item = document.querySelector(".menuItem");
var target = document.querySelector(".dropTarget");

item.addEventListener("dragstart", function(e) {
    e.dataTransfer.setData("text/plain", e.target.dataset.type);
    e.dataTransfer.setData("id", e.target.id);
});

target.addEventListener("drop", function(e) {
    var id = e.dataTransfer.getData("id");
    var type = e.dataTransfer.getData("text/plain");
    this.appendChild(document.querySelector("#" + id));
});
```

## 게임에서의 활용

Canvas 내부적으로 Drag 이벤트를 처리할 수 있으므로 게임 제작 시에는 자주 사용하진 않을 것 같다.

다만 인게임과 Canvas 외부 요소 사이의 드래그 이벤트가 필요하다거나 인게임에 컴퓨터 파일을 드래그 한다거나 하는 일도 있을 수 있으므로 알아두는 것이 좋을 것 같다.

# GeoLocation

## 개요

웹에서 사용자의 현재 위치를 위도/경도 정보로 확인할 수 있는 API이다. 

위치 정보 획득 방법은 아래 3가지가 있다. HTML5 API에서는 아래 방법들을 조합해서 사용한다.

- IP 주소 기반 : 컴퓨터 기기에 IP를 부여하는 ISP에서 정보를 넘겨받아 확인. 정확히는 ISP의 위치가 잡힌다.
- GPS 기반 : GPS 단말이 있어야만 사용할 수 있다. 위성으로부터 정보를 받기 때문에 시간이 오래 걸리고 배터리 소모가 크다.
- 이동 통신 기반 : 이동 통신 기지국을 활용
- Wi-Fi 기반 : Wi-Fi 송수신을 위한 AP를 이용해 위치를 확인

기기 환경과 유저의 설정에 따라 정확도가 떨어질 수 있으며, GPS 사용을 위해서는 별도로 유저 동의가 필요할 수 있다.

지오로케이션 API의 사용법은 *일회성 위치 정보 요청*과 *반복적인 위치 업데이트* 두 가지가 있다.

## 사용 예시

### 일회성 위치 정보 요청

```javascript 
var geolocation = navigator.geolocation;
var options = {
    enableHighAccuracy: false, 
    timeout: 30000, 
    maximumAge: 0
};
geolocation.getCurrentPosition(success, error, options);

function success(position) {
    var coords = position.coords;
    var date = new Date(position.timestamp);
    
    var latitude = coords.latitude;
    var longitude = coords.longitude;
    var accuracy = coords.accuracy;
}

function error(positionError) {
    switch (positionError) {
    case 1:
    	console.log("사용자가 권한 부여를 거부하였습니다.");
        break;
    case 2:
    	console.log("내부 오류로 위치 정보를 가져오지 못했습니다.");
        break;
    case 3:
    	console.log("Timeout 초과로 정보를 가져오지 못했습니다.");
        break;
    }
}
```

### 반복적인 위치 업데이트 

한번 요청하면 지속적으로 위치 정보를 업데이트하는 기능으로 `watchPosition()` 함수를 사용한다.

함수의 실행결과로 `id`를 반환하는데, 이 id를 `clearWatch()` 함수에 파라미터로 전달하여 위치 정보 업데이트를 중지한다.

디바이스의 위치가 변경될 때마다 `success` 콜백을 동작시킨다.

```javascript
var geolocation = navigator.geolocation;
var options = {
    enableHighAccuracy: false, 
    timeout: 30000, 
    maximumAge: 0
};
var watchId = geolocation.watchPosition(success, error, options);

function success(position) {
    var coords = position.coords;
    var date = new Date(position.timestamp);
    
    var latitude = coords.latitude;
    var longitude = coords.longitude;
    var accuracy = coords.accuracy;
}

function error(positionError) {
    switch (positionError) {
    case 1:
    	console.log("사용자가 권한 부여를 거부하였습니다.");
        break;
    case 2:
    	console.log("내부 오류로 위치 정보를 가져오지 못했습니다.");
        break;
    case 3:
    	console.log("Timeout 초과로 정보를 가져오지 못했습니다.");
        break;
    }
}

function stopWatching() {
    geolocation.clearWatch(watchId);
}
```

## 게임에서의 활용

HTML5 게임의 강점 중 하나는 바로 다양한 플랫폼과 기기에서 동일한 경험을 갖게 하는 것에 있다.

그러나 GeoLocation API를 서로 다른 기기에서 동일한 결과를 보장하지 않는다.

당장 데스크탑에서는 ISP의 정보가 나타날 뿐이다. 

만약 포켓몬 GO 처럼 GPS가 있어야만 실행할 수 있다면 활용할 수 있는 여지가 있겠지만

어뷰징에 취약한 HTML5 환경의 특성 상, 위치 정보를 키 포인트으로 활용하기는 힘들 것으로 보인다.


# WebStorage

## 개요

웹 스토리지는 쿠키를 개선한 기술이다.

도메인 별로 저장되므로 서로 다른 도메인의 스토리지를 직접 참조할 수 없다.

서로 다른 페이지라고 해도 동일 도메인이라면 동일 저장소를 참조한다. 따라서 도메인 내에 여러 페이지가 있고 페이지 별로 다른 값을 저장하고자 한다면 키를 길게 하자.

### 쿠키의 문제점

- 네트워크 부하 유발
    - 서버 요청 시, 클라이언트의 쿠키가 함께 전송된다.
- 보안상의 문제
    - 쿠키는 전송 과정에서 쉽게 탈취 및 조작될 수 있다.
- 쿠키의 차단
    - 위의 문제로 인해 대부분의 브라우저에서 쿠키를 차단하고 있다.
- 제한적인 용량
    - 쿠키의 용량은 기껏해야 4kb 정도이다.

### 웹 스토리지와 쿠키의 유사점
- 이름과 값의 단순한 형태로 데이터를 저장한다.
- 클라이언트의 공간에 데이터를 저장한다.

### 웹 스토리지와 쿠키의 차이점
- 웹 스토리지 데이터는 서버로 전송되지 않는다.
- 평균적으로 5Mb 이상의 용량을 제공한다.

### 웹 스토리지의 종류
- 세션 스토리지
    - 브라우저의 세션 기간만 데이터를 유지
    - 동일한 브라우저(탭)에서 리프레시 해도 데이터 유지
    - `location.href`로 리다이렉트 후, 뒤로가기로 돌아가도 데이터 유지
    - 다른 브라우저(탭)을 열어 게임을 실행할 경우 데이터 유실
- 로컬 스토리지 
    - 로컬 스토리지는 브라우저를 닫아도 데이터를 삭제하지 않는다.
    - 파일로 저장되며 크롬의 경우 `/Local Settings/Application Data/Google/Chrome/UserData/Default/Local Storage`에 저장

### 로컬 스토리지의 데이터 공유
- 서로 다른 브라우저는 로컬 스토리지 저장 파일이 다르기 때문에 공유할 수 없다.
- 동일한 브라우저 여러 개에서 동일한 도메인에 접속한 경우, 로컬 스토리지를 공유해서 사용할 수 있다.
    - 로컬 스토리지가 변경될 경우 window에 storage 이벤트가 발생

## 사용법

기본적인 사용법은 다음과 같다. 

```javascript
try {
    if (window.localStorage) {
        localStorage.setItem("test", "test-value");
        localStorage.getItem("test");
        localStorage.removeItem("test");
    }
    
    if (window.sessionStorage) {
        sessionStorage.setItem("test2", "test-value");
        sessionStorage.getItem("test2");
        sessionStorage.removeItem("test2");
    }
} catch (exception) {
    // 용량 초과 시, QuotaExceededError 발생 
    return exception;
} finally {
    localStorage.clear();
    sessionStorage.clear();
}
```

로컬 스토리지 공유 

```javascript
window.addEventListener("storage", function(e) {
    console.log(e.key);
});
```

## 게임에서의 활용 

다이노볼즈에서는 공지사항 확인 여부를 로컬 스토리지에 저장하고 있다.
[링크](https://github.com/sundaytoz/instant-games/blob/master/toztan/WebContent/js/manager/NoticeManager.js#L102)

또한 Facebook Instant SDK에서는 유저의 이름과 프로필 이미지 URL을 로컬 스토리지에 저장하는 것을 권장하고 있다.

# IndexedDB

클라이언트 브라우저에 구조적 데이터를 저장할 수 있어서 오프라인에서도 작업할 수 있다.

MDN 웹 도큐먼트를 보면 브라우저 및 설정에 따라 DB 용량 제한이 다를 수 있다.

- 파이어폭스는 50MB 이상의 용량이 필요할 경우 권한 승인 요청 인터페이스가 노출된다.
- 크롬은 브라우저 사용 가능 용량에 따라 다르다.

키-값 쌍으로 데이터를 저장하며, 이 키들을 이용해 인덱스를 만들 수 있고 이를 객체 조회에 활용한다.

트랜잭션 데이터베이스 모델 기반으로 동작한다. 
인덱스, 테이블, 커서 등의 작업은 모두 트랜잭션 내에서 수행되어야 한다.
indexedDB는 자동 커밋으로 동작하며 수동 커밋은 지원하지 않는다.

비동기 방식으로 동작하며 동작이 완료될 때 콜백 이벤트를 받아 처리해야 한다.
따라서 동기적으로 관련 작업을 처리하고 싶다면 Promise를 이용해 래핑해야 한다.

SQL을 사용하지 않고 함수 기반으로 데이터 저장, 수정, 검색, 삭제를 수행한다.

특히 검색을 위해선 인덱스를 통해 생성한 커서를 사용해야 한다.

동일 근원 정책을 따르므로 프로토콜, 도메인, 포트가 같은 경우 indexedDB 를 공유하고 다를 때는 공유하지 않는다.

`KeyRange API`를 사용해서 인덱스 값에 대해 범위 검색으로 데이터를 추출할 수 있다.

## 사용법

[DB를 여는 사용 예 (다이노볼즈)](https://github.com/sundaytoz/instant-games/blob/dino_indexed_db/toztan/WebContent/js/manager/StaticManager.js#L31)

```javascript
this.openStaticDB = function() {
    var promise = new Promise(function(resolve, reject) {
        if (!window.indexDB) {
            StaticManager.dbConnect = null;
            reject("indexedDB not allowed.");
        }
        
        var staticDB = indexedDB.open("dino_static");
        staticDB.addEventListener("upgradeneeded", function() {
            StaticManager.dbConnect = staticDB.result;
            if (StaticManager.dbConnect.objectStoreNames.contains("dino_static") === false) {
                StaticManager.dbConnect.createObjetStore("dino_static", {keyPath: "name"});
            }
        });
        
        staticDB.addEventListener("success", function() {
            StaticManager.dbConnect = staticDB.result;
            resolve(StaticManager.dbConnect);
        });
        
        staticDB.addEventListener("error", function(err) {
           StaticManager.dbConnect = null;
           reject(JSON.stringify(err));
        });
    });
    return promise;
};
```

[DB에서 데이터 조회 예 (다이노볼즈)](https://github.com/sundaytoz/instant-games/blob/dino_indexed_db/toztan/WebContent/js/manager/StaticManager.js#L57)

```javascript
this.getIndexedData = function() {
    var promise = new Promise(function(resolve, reject) {
        if (!window.indexedDB || !StaticManager.dbConnect) {
            StaticManager.dbConnect = null;
            reject("indexedDB not allowed.");
        }
        
        var tx = StaticManager.dbConnect.transaction(["dino_static"], "readonly");
        var objectStore = tx.objectStore("dino_static");
        var request = objectStorage.getAll();
        request.addEventListener("success", function() {
            var result = {};
            for (var i = 0; i < request.result.length; i++) {
                this[request.result[i].name] = new StaticModel(request.result[i].name, request.result[i].version, JSON.parse(request.result[i].data))
            }
            resolve();
        });
        request.addEventListener("error", function() {
            reject("Transaction Error.");
        });
    });
    return promise;
};
```

[DB 데이터 수정(다이노볼즈)](https://github.com/sundaytoz/instant-games/blob/dino_indexed_db/toztan/WebContent/js/manager/StaticManager.js#L81)

```javascript
this.updateIndexedData = function(inName, inVersion, inData) {
    var promise = new Promise(function(resolve, reject) {
        if (!window.indexedDB || !StaticManager.dbConnect) {
            StaticManager.dbConnect = null;
            reject("indexedDB not allowed.");
        }
        
        var data = {
            name: inName, 
            version: inVersion, 
            data: JSON.stringify(inData)
        };
        
        var tx = StaticManager.dbConnect.transaction(["dino_static"], "readwrite");
        var objectStore = tx.objectStore("dino_static");
        var request = objectStore.put(data);
        request.addEventListener("success", function() {
            resolve(data);
        });
        request.addEventListener("error", function() {
            reject("db update failed: " + data.name);
        });
    });
    return promise;
};
```

## 게임에서의 활용

웹 스토리지와 달리 용량 제한에서 자유롭기 때문에 스태틱 데이터를 캐싱하는 데 활용할 수 있다.

현재 다이노볼즈에 적용 예정이다.

