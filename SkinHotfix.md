본 기능은 스킨제작자가 지원하지 않은 기능을 사후에 추가로 지원해주는 기능을 나열합니다.

# 속성 추가
* 관련파일: [/browser/trunk/lib/blog.skin.php lib/blog.skin.php]
* 함수: addAttribute

마이크로포맷을 지원하기 위해, 스킨에 들어가지 않은 속성을 추가할 수 있는 기능입니다.
태그에 어떤 속성을 추가해야하는 경우, 원하는 태그를 선택하기 위해 "태그이름"과, "속성"="값"을 조건으로 줍니다. 그리고 추가하기 원하는 속성과 값을 인자로 줍니다. 다음 예는 href="[##_article_rep_link##]" 가 들어 있는 a 태그를 골라 rel="bookmark"와 title="[##_article_rep_title_##]"를 추가합니다.

	
	function tuneSkin(& $skin) {
	    addAttribute( $skin, 'a', 'href', '##_article_rep_link_##',
	           array( 'rel' => 'bookmark', 'title' => "[##_article_rep_title_##]" ) );
	}
	
