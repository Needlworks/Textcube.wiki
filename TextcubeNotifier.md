이 페이지에서는 텍스트큐브 알리미의 기능과 구현 방법에 대해 설명합니다.

[[PageOutline(2-3,목차,pullout)]]

# 기존 프로그램

## 기존 프로그램 목록

* http://eslife.tistory.com/210
* http://wiziple.net/tt/89
* http://lawlite.tistory.com/105
* http://decoder.tistory.com/134

## 기존 프로그램에 대한 의견들

1. 자신이 작성한 글과 남이 작성한 글을 구분할 수 있어야 한다. (자신이 작성한 댓글은 알려줄 필요가 없다.)
1. 알리미 새 버전을 알려주는 기능이 있으면 유용하다.

# 글을 받아오는 방법

## RSS를 이용하는 방법

현재 이용하고 있는 방법입니다. 다음과 같은 주소를 사용합니다.

*댓글* ::
  /tc/rss/comment
*걸린글* ::
  /tc/rss/trackback
*댓글 알리미* ::
  /tc/rss/notifycomment

여기에서 notifycomment는 loginid와 key를 POST 형식으로 전달해야만 합니다. key값은 비밀번호가 기본값이며 *환경설정 > 계정 정보 > API 용 비밀번호*에서 변경할 수 있습니다. 올바른 값을 보내지 않을 경우 (403) 사용할 수 없음 오류가 돌아옵니다.

## ATOM을 이용하는 방법

1.6.1부터 지원할 예정입니다.

* 관련 표준
  * [RFC 4287](http://tools.ietf.org/html/rfc4287)
  * [RFC 5023](http://tools.ietf.org/html/rfc5023)

## HTML을 이용하는 방법

HTML을 직접 받아서 분석하는 방법입니다. 현재 나와있는 댓글 알리미는 거의 모두 이 방법을 사용하고 있습니다. 다음 주소를 사용합니다.

*댓글* ::
  /tc/owner/entry/comment
*걸린글* ::
  /tc/owner/entry/notify
*댓글 알리미* ::
  /tc/owner/entry/trackback

메일 주소와 비밀번호를 이용해서 로그인 세션을 유지해야 합니다.

# 현재 상태

*SVN 저장소* ::
  http://dev.tattersite.com/svn/textcubenotifier/

RSS를 받아와서 출력하는 부분까지 작성되어 있습니다.

# 작업할 것들

1. 설정 파일 저장하기, 불러오기. 설정 화면 추가하기.
1. 글을 목록으로 출력하기.