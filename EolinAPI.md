[[PageOutline(2-3,목차,pullout)]]
# EAS (Eolin Antispam Service)
댓글과 트랙백이 달릴 때마다 스팸인지 아닌지 구분해주는 스팸 필터링 API입니다.
모든 댓글과 트랙백은 EAS 서버로 전송되어 스팸 필터링 알고리즘에 의해 스팸인지 아닌지 여부가 판별되어 그 결과가 전송되어 돌아옵니다.

## API Protocol
다음과 같은 XML-RPC를 사용합니다.

* Service URL : http://antispam.eolin.com/RPC/index.php

### Method: `checkSpam`
=### Parameters=
|| *Name_' || '''Type''' || '_Content (댓글,방명록 / 트랙백)* ||
|| `blogStr` || string || API를 사용하는 블로그의 URL ||
|| `type` || int || 1 트랙백, 3 = 방명록 ||
|| `name` || string || 등록한 사람 이름 / 트랙백한 사이트 제목 ||
|| `title` || string || 빈 문자열 / 트랙백 글 제목 ||
|| `url` || string || 홈페이지 / 퍼머링크 ||
|| `content` || string || 댓글 내용 / excerpt 내용 ||
|| `sourceIP` || string || client IP / sender IP ||

=### Returns=
|| *Key Name_' || '''Type''' || '_Content* ||
||`result` || bool || 스팸이면 `true`, 스팸이 아니면 `false`||

=### Faults=
|| *Error code_' || '_Meaning* ||
|| 1 || wrong call name ||
|| 2 || missing parameters ||
|| 3 || service unavailable ||

# Eolin Tag Suggest
글을 작성하고 태그를 지정할 때, 사람에게는 같은 뜻이지만 컴퓨터에게는 다른 형태로 적히지 않게 하여 태그가 분류 기능을 좀더 유용하게 수행할 수 있도록 다른 사람들이 작성한 태그를 자동완성으로 보여줄 때 사용되는 API입니다.

# Eolin Local Suggest
태그와 마찬가지로 지역태그를 작성할 때, 같은 지역이지만 비슷한 다른 이름으로 쓰여 중복된 데이터가 생기거나 혼란을 겪는 일을 방지하기 위해 자동완성으로 지역태그를 보여줄 때 사용되는 API입니다.