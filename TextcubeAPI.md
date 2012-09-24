이 페이지에서는 텍스트큐브 1.6부터 추가되는 API에 대하여 설명합니다.

[[PageOutline(2-3,목차,pullout)]]
# 개요
 텍스트큐브 API (_Textcube_ Application Programming Interface) 는 텍스트큐브의 자료형 또는 환경에 접근하여 데이터를 추가/수정/삭제하거나 환경에 관하여 설정된 값들을 얻거나 변경/추가할 수 있는 규약을 포함하는 인터페이스입니다. 일반적으로 글을 쓸 때 사용하는 BlogAPI (metaWeblogAPI나 BloggerAPI)는 글을 작성하는 부분에 초점이 맞춰져 있는 반면에, 텍스트큐브 API는 사용하는 텍스트큐브 전반에 대한 모든 데이터형에 대한 CRUD (Create /Retrieve /Update /Delete)를 지원합니다.

# 기본 사항
* 텍스트큐브 API는 [ATOM](http://atomenabled.org/) 규격([RFC4287](http://www.ietf.org/rfc/rfc4287.txt))을 따릅니다. (2007년 12월 8일 논의)
* 인증은 Request-response를 기준으로 한시적으로 이루어집니다. 세션 인증을 통한 기간 인증은 지원하지 않습니다. (2008년 1월 5일 논의)
* API Key의 인증 정도에 따라 텍스트큐브 API의 동작이 제약 받을 수 있습니다. 권한에 따라 다른 API Key가 필요합니다.
