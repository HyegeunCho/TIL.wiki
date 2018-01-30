# TIP 

- FBInstant 로딩 시, WireShark로 HTTPS 헤더를 열어서 캐시 설정 확인해보기
- IO를 줄여야 한다. (request / response를 줄이자)
- Canvas 외부 문서를 만들 때 동적으로 생성하는 것이 더욱 빠를 수 있다.

# 개요

High Performance Web Sites 책의 내용을 요약

이 책은 2007년에 출간된 책으로 HTTP1.1을 기반으로 쓰여졌다.

HTML5 게임도 기본적으로 Web 환경에서 동작하므로 기본적인 Web 성능 향상 기법을 숙지하면 유리할 듯.

# HTTP Overview

웹 환경에서의 통신은 모두 Hyper Text Tranfer Protocol로 이루어진다.

HTTP는 request와 response로 이루어진 클라이언트와 서버 사이의 통신 규약이다.

## Compression

Response의 크기는 compression 헤더로 줄일 수 있다. 다만 브라우저와 서버에서 해당 기능을 지원해야 한다.

## Conditional GET Request

request와 response에 cache 설정을 해두면 브라우저에 해당 정보가 저장(캐싱)된다.

캐싱된 정보를 다시 서버에 요청할 경우 서버에서는 304 status code로 response를 보내준다. 이때 response의 body가 생략되므로 response를 받는 시간이 줄어들어 성능이 향상된다.

## Expires

그러나 단순히 캐싱만 할 경우에도 여전히 request는 발생한다. 

request를 보내면 서버에서 단지 헤더 정보 밖에 없다고 해도 response를 받아야 하며 이 또한 네트워크 소모다.

뿐만 아니라 브라우저는 기본적으로 동시에 2 ~ 6 개의 request만 보낼 수 있다.

따라서 이미 캐싱된 정보를 request할 경우 정작 필요한 request는 앞선 요청의 response가 올 때까지 기다려야 한다.

request 헤더에 expire를 설정해두면 브라우저 자체에서 request를 보내지 않는다.

## Keep-Alive

HTTP는 새로운 request를 보낼 때마다 새로운 소켓을 열어야 한다.

