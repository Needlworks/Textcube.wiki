* [wiki:skinpredefined 정의스타일]
* [wiki:replacer1.0 Tattertools 1.0 스킨 규격]
* [wiki:skinWysiwyg 에디터에 스킨 스타일 반영을 위한 wysiwyg.css 파일 설명]
* [wiki:skin/index_xml 스킨 정보 파일 설명]

*Textcube 1.8 기준 치환자*

 ~~이미 삭제~~

 _추가 예정_

 _~~삭제 예정~~_

*추가 확정*

*~~삭제 확정~~*

----

* global_static_replacer
   * ![##_title_##] :  블로그제목
   * ![##_rss_url_##] : RSS 주소
   * ![##_response_rss_url_##] : 전체 댓글+트랙백 RSS 주소 (1.6에서 추가됨)
   * ![##_comment_rss_url_##] : 전체 댓글+트랙백 RSS 주소 (자동 삽입: 1.6에서 추가됨)
   * ![##_trackback_rss_url_##] : 전체 댓글+트랙백 RSS 주소 (자동 삽입: 1.6에서 추가됨)
   * ![##_meta_http_equiv_keywords_##] : 블로그 태그 목록. (1.6에서 추가됨) 
    * <meta http-equiv="Keywords" content="[##_meta_http_equiv_keywords_##]" /> 와 같은 형태로 메타태그로 head에 사용 가능.
   * ![##_owner_url_##] : 관리자 주소
   * ![##_blog_link_##] : Blog 주소
   * ![##_localog_link_##] : 위치로그 주소
   * ![##_taglog_link_##] : Tag 로그 주소
   * ![##_keylog_link_##] : 키로그 페이지 주소
   * ![##_guestbook_link_##] : 방명록 주소
   * ![##_image_##] : 블로그 이미지
   * ![##_desc_##] : 블로그 설명
   * ![##_blogger_##] : 블로거
   * ![##_tattertools_name_##] : Tattertools *레거시 루틴*
   * ![##_tattertools_version_##] : 1.1 *레거시 루틴*
   * ![##_textcube_name_##] : Textcube
   * ![##_textcube_version_##] : 1.5
* global_static_replacer_block
   * ![##_calendar_##] : 달력 : [wiki:tattercalendar 변환참조]
   * ![##_category_##] : 카테고리 Table style : [wiki:tattercategorytable 변환참조]
   * ![##_category_list_##] : 카테고리 xhtml style : [wiki:tattercategoryxhtml 변환참조]
* global_dynamic_replacer
   * ![##_page_title_##] : 페이지 제목 (*_레거시 루틴 (Tattertools 1.0)_*)
     * ![##_title_##] 및 <s_page_title>을 참고.
   * ![##_count_total_##] : 전체 방문자
   * ![##_count_today_##] : 오늘 방문자
   * ![##_count_yesterday_##] : 어제 방문자
* 내부 사용 치환자(사용해서는 안됨)
   * ![##_SKIN_html_start_##] : 스킨 html이 시작되는 부분에 자동 삽입되는 치환자.
   * ![##_SKIN_html_end_##] : 스킨 html이 끝나는 부분에 자동 삽입되는 치환자.
   * ![##_SKIN_head_start_##] : 스킨 head 영역이 시작되는 부분에 자동 삽입되는 치환자.
   * ![##_SKIN_head_end_##] : 스킨 head 영역이 끝나는 부분에 자동 삽입되는 치환자.
   * ![##_SKIN_body_start_##] : 스킨 body 영역이 시작되는 부분에 자동 삽입되는 치환자.
   * ![##_SKIN_body_end_##] : 스킨 body 영역이 끝나는 부분에 자동 삽입되는 치환자.
 
----

* Part
   * <s_t3> : 블로그 작동에 필요한 스크립트 삽입 영역 지정.
     * </s_t3> 와 함께 header영역의 스크립트, footer 영역의 스크립트를 삽입함.

* title_Part
   * <s_page_title> : 페이지 제목 영역
     * ![##_page_post_title_##] : 현재 페이지에 따른 부가 제목 영역 (글 제목, 검색 결과 등)
* cover_Part
   * <s_cover> : 표지 영역
     * <s_cover_rep> : 표지 플러그인 출력의 반복 영역
       * ![##_cover_content_##] : 표지 플러그인 출력 부분
* ~~ metapage_Part ~~ (1.5.1 에서 삭제되었음)
   * ~~ <s_meta> : 메타페이지 영역 ~~
     * ~~ <s_metapage> : 메타페이지 플러그인 및 구성요소 출력 반복 영역 ~~
* Search_Part -> Entry Part 가질 수 있음
   * <s_list> : 검색결과
     * ![##_list_conform_##] : 검색 조건
     * ![##_list_count_##] : 검색 카운트
     * <s_list_rep> : 검색결과 항목
       * ![##_list_rep_link_##] : 검색 결과 항목 주소
       * ![##_list_rep_regdate_##] : 검색 결과 항목 등록일
       * ![##_list_rep_title_##] : 검색 결과 항목 제목
       * ![##_list_rep_rp_cnt_##] : 검색 결과 항목 코멘트수
       * ![##_list_rep_author_##] : 작성자 이름(Tistory S1에서 추가)
   * <s_rplist> : 댓글 검색 결과 -> 검색시 가질 수 있음
     * ![##_rplist_conform_##] : 댓글 검색 조건
     * ![##_rplist_count_##] : 댓글 검색 카운트
     * <s_rplist_rep> : 댓글 검색 결과 항목
       * ![##_rplist_rep_link_##] : 댓글 검색 결과 항목 주소
       * ![##_rplist_rep_regdate_##] : 댓글 검색 결과 항목 등록일
       * ![##_rplist_rep_body_##] : 댓글 검색 결과 항목 내용
       * ![##_rplist_rep_name_##] : 댓글 검색 결과 항목 작성자
   * <s_tblist> : 트랙백 검색 결과 -> 검색시 가질 수 있음 (From Textcube 1.5)
     * ![##_tblist_conform_##] : 트랙백 검색 조건
     * ![##_tblist_count_##] : 트랙백 검색 카운트
     * <s_tblist_rep> : 트랙백 검색 결과 항목
       * ![##_tblist_rep_link_##] : 트랙백 검색 결과 항목 주소
       * ![##_tblist_rep_subject_##] : 트랙백 제목
       * ![##_tblist_rep_regdate_##] : 트랙백 검색 결과 항목 등록일
       * ![##_tblist_rep_body_##] : 트랙백 검색 결과 항목 내용
  * Tag_Part
    * <s_tag> : 태그 클라우드
      * <s_tag_rep> : 태그 항목
        * ![##_tag_link_##] : 태그 링크 주소
        * ![##_tag_class_##] : 사용도에 따른 중요도
        * ![##_tag_name_##] : 태그 이름
  * Location_Part
    * <s_local> : 위치로그
      * <s_local_spot_rep> : 위치로그 항목
       * ![##_local_spot_depth_##] : 위치로그 단계
       * ![##_local_spot_##] : 위치
     * <s_local_info_rep> : 위치로그 항목에 따른 글, local_spot_rep에 삽입됨
       * ![##_local_info_depth_##] : 항목의 단계
       * ![##_local_info_link_##] : 항목 링크
       * ![##_local_info_title_##] : 항목 제목
       * ![##_local_info_author_##] : 항목 작성자 이름(Tistory S1에서 추가)
  * Keyword_page_Part : 키로그 페이지. 등록된 키로그를 모두 보여줍니다. 
    * (해당 페이지는 키로그를 다루는 플러그인이 있을 경우에만 parsing 됩니다)
    * <s_keyword> : 키로그 페이지
      * <s_keyword_rep> : 키로그 반복 부분
        * ![##_onclick_keyword_##] : 키로그를 눌렀을 때 팝업을 띄우는 onclick 링크
        * ![##_keyword_label_##] : 키로그 이름
  * Line_Part : 라인 기능 출력 페이지. (라인 기능은 마이크로 블로깅 모듈들을 통합하는 기능입니다) (1.8에서 추가)
    * <s_line> : 라인 페이지
      * ![##_line_rssurl_##] : 라인의 RSS 주소
      * ![##_line_atomurl_##] : 라인의 ATOM 주소
      * <s_line_rep> : 라인 반복 부분
        * ![##_line_rep_regdate_##] : 라인이 등록된 시간
        * ![##_line_rep_content_##] : 라인의 내용
  * Guest_Part
    * <s_guest> : 방명록 : <div id="entry0Comment">![##_guest_##]</div>
      * <s_guest_input_form> : form 영역 : <form method="post" action="$blogURL/comment/add/0" onsubmit="return false" style="margin: 0">![##_guest_inpot_form_##]</form>
        * <s_guest_member>
          * ![##_guest_input_is_secret_##]
          * <s_guest_form> : 게스트모드 인풋 영역
            * ![##_guest_input_name_##] : 폼의 이름 항목 name
            * ![##_guest_name_##] : 폼의 이름 항목 기본 내용 
            * ![##_guest_input_password_##] : 폼의 암호 항목 name
            * ~~ ![##_guest_password_##] : 폼의 암호 항목 기본 내용 ~~
            * ![##_guest_input_homepage_##] : 폼의 홈페이지 항목 name
            * ![##_guest_homepage_##] : 폼의 홈페이지 항목 기본 내용
        * ![##_guest_input_comment_##] : 코멘트 : comment
        * ![##_guest_textarea_body_##] : 코멘트 인풋 항목 name : comment
        * ![##_guest_textarea_body_value_##] : 코멘트 인풋 항목 value : (empty)
        * ![##_guest_onclick_submit_##] : 작성 스크립트 : addComment(this, $entryId);return false;
      * <s_guest_container>
        * <s_guest_rep> : 방명록 항목 : <a id="comment{$commentItem!['id']}"></a>![##_guest_rep_##]
          * ![##_guest_rep_name_##] : 작성자 이름 : <a href="$homepage" name="comment{$comments->id}" onclick="return openLinkInNewWindow(this)">$name</a>
          * ![##_guest_rep_id_##] : 앵커 아이디, 이것이 지정되는 경우 방명록 항목에 앵커가 빠진다.
          * ![##_guest_rep_class_##] : 댓글 종류에 따른 클래스
          * ![##_guest_rep_date_##] : 작성일
          * ![##_guest_rep_onclick_delete_##] : 수정삭제 스크립트 : deleteComment({$commentSubItem!['id']});return false
          * ![##_guest_rep_onclick_reply_##] : 답글 스크립트 : commentComment({$commentItem!['id']});return false
          * ![##_guest_rep_desc_##] : 내용
          * ![##_guest_rep_link_##]
          * <s_guest_reply_container>
            * <s_guest_reply_rep> : 방명록 답글 : <a id="comment{$commentItem!['id']}"></a>![##_guest_reply_rep_##]
              * ![##_guest_rep_name_##] : 작성자 이름 : <a href="$homepage" name="comment{$comments->id}" onclick="return openLinkInNewWindow(this)">$name</a>
              * ![##_guest_rep_id_##] : 앵커 아이디, 이것이 지정되는 경우 방명록 항목에 앵커가 빠진다.
              * ![##_guest_rep_class_##] : 댓글 종류에 따른 클래스
              * ![##_guest_rep_date_##] : 작성일
              * ![##_guest_rep_onclick_delete_##] : 수정삭제 스크립트 : deleteComment({$commentSubItem!['id']});return false
              * ![##_guest_rep_desc_##] : 내용
              * ![##_guest_rep_link_##]
  * Entry_Keylog_And_Notice_Part 
    * <s_notice_rep> : 공지 : <s_article_rep>에 삽입됨에 유의
      * ![##_notice_rep_link_##] : 공지 항목 링크
      * ![##_notice_rep_title_##] : 공지 항목 제목
      * ![##_notice_rep_date_##] : 공지 작성일
      * ![##_notice_rep_date_modified_##] : 공지 수정일
      * ![##_notice_rep_desc_##] : 내용
      * ![##_notice_rep_author_##] : 작성자(Tistory S1에서 추가)
    * <s_keylog_rep> : 키로그 : <s_article_rep>에 삽입됨에 유의 (Textcube 1.5에서 추가)
      * ![##_keylog_rep_title_##] : 키로그 항목 제목
      * ![##_keylog_rep_date_##] : 키로그 작성일
      * ![##_keylog_rep_date_modified_##] : 키로그 수정일
      * ![##_keylog_rep_desc_##] : 내용
      * ![##_keylog_rep_author_##] : 키로그 작성자
    * <s_article_protected> : 보호글
      * ![##_article_rep_id_##]
      * ![##_article_rep_title_##] : 제목
      * ![##_article_rep_link_##]
      * ![##_article_rep_date_##] : 작성일
      * ![##_article_password_##] : 보호글 암호 항목 Name
      * ![##_article_dissolve_##] : 암호 입력 스크립트 : reloadEntry({$entry!['id']})
      * ![##_article_rep_author_##] : 작성자(Tistory S1에서 추가)
    * <s_article_rep> : 일반 글
      * ![##_article_rep_link_##] : 글의 링크
      * ![##_article_rep_title_##] : 글의 제목
      * ![##_article_rep_category_link_##] : 카테고리 링크
      * ![##_article_rep_category_##] : 카테고리
      * ![##_article_rep_date_##] : 등록일
      * ![##_article_rep_date_modified_##] : 최근 수정일
      * ![##_entry_archive_link_##] : 같은 날에 등록된 글 아카이브 링크
      * ![##_article_rep_desc_##] : 내용
      * ![##_article_rep_author_##] : 작성자(Tistory S1에서 추가)
      * ![##_article_rep_tb_cnt_id_##] : trackbackCount{$entry!['id']}
      * ![##_article_rep_tb_link_##] : 트랙백 위치 링크 스트립트 (트랙백 여닫기용 가능)
      * ![##_article_rep_response_rssurl_##] : 해당 글의 댓글+트랙백 RSS 주소 (1.6에서 추가)
      * ![##_article_rep_comment_rssurl_##] : 해당 글의 댓글 RSS 주소 (1.6에서 추가)
      * ![##_article_rep_trackback_rssurl_##] : 해당 글의 트랙백 RSS 주소 (1.6에서 추가)      
      * ![##_article_rep_response_atomurl_##] : 해당 글의 댓글+트랙백 ATOM 주소 (1.8에서 추가)
      * ![##_article_rep_comment_atomurl_##] : 해당 글의 댓글 ATOM 주소 (1.8에서 추가)
      * ![##_article_rep_trackback_atomurl_##] : 해당 글의 트랙백 ATOM 주소 (1.8에서 추가)      
      * <s_tb_count> : 트랙백 개수 출력 영역[wiki:dynamiccount 관련글]
        * ![##_article_rep_tb_cnt_##] : 트랙백 수 : ($entry!['trackbacks'])
      * ![##_article_rep_rp_cnt_id_##] : commentCount{$entry!['id']}
      * ![##_article_rep_rp_link_##] : 코멘트 위치 링크 스트립트 (코멘트 여닫기용 가능)
      * <s_rp_count> : 코멘트 개수 출력 영역[wiki:dynamiccount 관련글]
        * ![##_article_rep_rp_cnt_##] : 코멘트 수 : <span id="commentCount{$entry!['id']}">({$entry!['comments']}) or (emptry string)</span>
      * ![##_article_rep_id_##]
      * ~~![##_article_div_area_##]~~ : ~~Deprecated~~
      * <s_ad_div> : 글의 어드민 영역
        * ![##_s_ad_m_link_##] : 수정링크
        * ![##_s_ad_m_onclick_##] : 창모드 수정 스크립트
        * ![##_s_ad_s1_label_##] : 상태 전이 표시 1
        * ![##_s_ad_s2_label_##] : 상태 전이 표시 2
        * ~~![##_s_ad_s1_onclick_##]~~ : ~~이런거 없음~~
        * ![##_s_ad_s2_onclick_##] : 상태 2로 전이 스크립트
        * ![##_s_ad_t_onclick_##] : 트랙백 관리창 스크립트
        * ![##_s_ad_d_onclick_##] : 삭제창 스크립트
      * <s_tag_label> : 글에 해당하는 태그 영역
        * ![##_tag_label_rep_##] : 태그 나열
      * <s_tb> : 트랙백 영역 : <div id="entry{$entry!['id']}Trackback" style="display:$style">![##_tb_##]</div>
        * ![##_tb_address_##] : 트랙백 주소 : <span onclick="copyUrl('$defaultURL/trackback/$entryId')">$defaultURL/trackback/$entryId</span>
        * <s_tb_container>
          * <s_tb_rep> : 트랙백 항목
            * ![##_tb_rep_url_##]
            * ![##_tb_rep_site_##]
            * ![##_tb_rep_date_##]
            * ![##_tb_rep_onclick_delete_##] : : deleteTrackback({$trackback!['id']}, $entryId)
            * ![##_tb_rep_title_##]
            * ![##_tb_rep_desc_##]
      * <s_rp> ; 코멘트 영역 : <div id="entry{$entry!['id']}Comment" style="display:$style">![##_rp_##]</div>
        * <s_rp_container>
          * <s_rp_rep> : 코멘트 항목 : <a id="comment{$comments->id}"></a>![##_rp_rep_##]
            * ![##_rp_rep_name_##] : 코멘터 이름 : <a href="$homepage" onclick="return openLinkInNewWindow(this)">$name</a>
            * ![##_rp_rep_class_##] : 종류에 따른 클래스
            * ![##_rp_rep_date_##]
            * ![##_rp_rep_link_##] : 코멘트 퍼머링크 
            * ![##_rp_rep_id_##] : 코멘트 앵커 아이디, 이것이 지정되는 경우 코멘트 영역에 앵커가 빠진다.
            * ![##_rp_rep_onclick_delete_##] : : deleteComment({$comments->id});return false
            * ![##_rp_rep_onclick_reply_##] : : commentComment({$comments->id});return false
            * ![##_rp_rep_desc_##] : 내용 : 비밀인경우 <div class="hiddenComment" style="font-weight: bold; color: #e11">비밀 댓글&gt;&gt;</div> 가 앞에 추가됨, 링크의 경우 <a href="$link" onclick="return openLinkInNewWindow(this)" rel="external nofollow">$link</a>로 변환, 스타일에 볼드, 빨간색이 지정되는 문제는 수정예정.
            * <s_rp2_container>
              * <s_rp2_rep> : 코멘트 댓글 : <a id="comment{$comments->id}"></a>![##_rp2_rep_##]
                * ![##_rp_rep_name_##] : : <a href="$homepage" onclick="return openLinkInNewWindow(this)">$name</a>
                * ![##_rp_rep_class_##] : 종류에 따른 클래스
                * ![##_rp_rep_id_##] : 코멘트 앵커 아이디, 이것이 지정되는 경우 코멘트 영역에 앵커가 빠진다.
                * ![##_rp_rep_date_##]
                * ![##_rp_rep_link_##]
                * ![##_rp_rep_onclick_delete_##] : : 상동
                * ![##_rp_rep_desc_##]
        * <s_rp_input_form> : : <form method="post" action="$blogURL/comment/add/$entryId" onsubmit="return false" style="margin: 0">![##_rp_input_form-##]</form>
          * <s_rp_member>
            * <s_rp_guest>
              * ![##_rp_input_name_##] : form name 용 : name
              * ![##_rp_input_password_##] : form name 용 : password
              * ![##_rp_input_homepage_##] : form name 용 : homepage
              * ![##_guest_name_##]
              * ![##_guest_homepage_##]
              * ~~![##_rp_admin_check_##]~~ : ~~deprecated~~
              * ![##_미정_##] : 각 form의 id와 label은 ![##_rp_input_{part}_##]_![##_article_rep_id_##] 권장
            * ![##_rp_input_is_secret_##]
          * ![##_rp_input_comment_##] : : comment
          * ![##_rp_onclick_submit_##] : : addComment(this, $entryId);return false;
          * ![##_rp_textarea_body_##] : : comment
          * ![##_rp_textarea_body_value_##] : empty
          * ![##_미정_##] : textarea의 id와 label은 ![##_rp_textarea_body_##]_![##_article_rep_id_##] 권장
  * Sidebar Part
    * <s_sidebar> : 사이드바 영역 지정
      * <s_sidebar_element> : 패널 영역 지정
----

  * Common_Part
    * <s_paging> : 페이징 영역 : ![##_paging_##]
      * ![##_prev_page_##]> : 이전 페이지 링크 : href='$url$prefix{$paging['prev']}$postfix' 또는 블랭크
        * From *_Textcube''''' 1.5 : <s_paging> 밖에서도 사용할 수 있습니다. ('''''레거시 루틴_*(1.0)) 그러나 특정 조건 에서 지원되지 않을 수 있습니다.
      * <s_paging_rep>
        * ![##_paging_rep_link_##] : : href='블라' or empty
        * ![##_paging_rep_link_num_##] : : <span>1</span> or <span class="selected">5</span>
      * ![##_next_page_##] : 다음 페이지 링크 : href='$url$prefix{$paging['next']}$postfix' 또는 블랭크
        * From *_Textcube''''' 1.5 : <s_paging> 밖에서도 사용할 수 있습니다. ('''''레거시 루틴_*(1.0)) 그러나 특정 조건 에서 지원되지 않을 수 있습니다.
      * ![##_no_more_prev_##] : : no-more-prev or empty
      * ![##_no_more_next_##] : : no-more-next or empty
    * <s_rct_notice> : 최근 공지
      * <s_rct_notice_rep> : 공지항목
        * ![##_notice_rep_link_##]
        * ![##_notice_rep_title_##]
    * <s_search> : 검색 부분
      * ![##_search_name_##] : : search
      * ![##_search_text_##]
      * ![##_search_onclick_submit_##] : : try{window.location.href='$blogURL/search/' + document.getElementsByName('search')[0].value.replaceAll('%', '%25'); return false;}catch(e){}
    * <s_random_tags> : 태그영역, repeat
      * ![##_tag_link_##]
      * ![##_tag_class_##] : : cloud1~5
      * ![##_tag_name_##]
    * <s_rctps> : 최근 작성한 글
      * (1.8에서 이 블럭이 추가되었고, 1.7까지는 s_rctps가 없이 바로 s_rctps_rep 만으로도 동작합니다. 이 블럭을 사용하면 해당 블럭이 자동으로 IE의 웹슬라이스 지원 영역이 됩니다.)
      * <s_rctps_rep> : 최근글
        * ![##_rctps_rep_link_##]
        * ![##_rctps_rep_title_##]
        * ![##_rctps_rep_rp_cnt_##]
        * ![##_rctps_rep_author_##] : 작성자 이름(Tistory S1에서 추가)
    * <s_rctrp> : 최근 코멘트 
      * (1.8에서 이 블럭이 추가되었고, 1.7까지는 s_rctrp가 없이 바로 s_rctrp_rep 만으로도 동작합니다. 이 블럭을 사용하면 해당 블럭이 자동으로 IE의 웹슬라이스 지원 영역이 됩니다.)
      * <s_rctrp_rep> : 최근 코멘트
        * ![##_rctrp_rep_link_##]
        * ![##_rctrp_rep_desc_##]
        * ![##_rctrp_rep_name_##]
        * ![##_rctrp_rep_time_##]
    * <s_rcttb> : 최근 트랙백 
      * (1.8에서 이 블럭이 추가되었고, 1.7까지는 s_rcttb가 없이 바로 s_rcttb_rep 만으로도 동작합니다. 이 블럭을 사용하면 해당 블럭이 자동으로 IE의 웹슬라이스 지원 영역이 됩니다.)
      * <s_rcttb_rep> : 최근 트랙백
        * ![##_rcttb_rep_link_##]
        * ![##_rcttb_rep_desc_##]
        * ![##_rcttb_rep_name_##]
        * ![##_rcttb_rep_time_##]
    * <s_archive_rep> : 아카이브
      * ![##_archive_rep_link_##]
      * ![##_archive_rep_date_##]
      * ![##_archive_rep_count_##]
    * <s_link_rep> : 링크
      * ![##_link_url_##]
      * ![##_link_site_##]
    * <s_page_error> : 404 에러 표시 영역. 1.5a4에 추가됨.