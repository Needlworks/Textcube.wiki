[[PageOutline]]
# *설치형 블로그란*
텍스트큐브는 설치형 블로그입니다. 설치형 블로그란 사용자가 웹 서버에 계정을 가지고 있거나 별도의 호스팅 서비스를 신청한 후 직접 설치하는 블로그를 의미합니다. 설치형 블로그는 블로그의 모든 부분을 사용자가 직접 바꿀 수 있으므로 - 심지어는 내부 구조까지 바꿀 수 있습니다. - 나만의 블로그를 만들 수 있습니다.

이와는 반대의 개념이 네이버 블로그나 이글루스 같은 서비스형 블로그입니다. 서비스형 블로그는 복잡한 설치 과정 대신 서비스를 신청하면 자동으로 블로그가 만들어 지므로 매우 편리합니다. 그러나 사용자가 직접 바꿀 수 있는 부분이 제한적이어서 사용자의 개성을 살리기에는 무리가 있습니다.

# *텍스트큐브 설치를 위한 준비사항 / 설치 서버환경*
* 상세 정보 : https://github.com/Needlworks/Textcube/wiki/requirements
* 웹 서버의 계정이나 호스팅 서비스
   * 텍스트큐브는 설치형 블로그입니다. 따라서 텍스트큐브를 설치할 계정이나 호스팅 서비스를 미리 신청해야 합니다.
* PHP 4.3.0 이상
* Apache 1.3 이상 ([mod_rewrite](http://help.tattertools.com/ko/Mod_rewrite) 혹은 mod_alias 를 지원하는 Apache module)
* MySQL 3.23 이상
   * 텍스트큐브 1.0은 유니코드를 사용하므로, 유니코드를 지원하는 MySQL 4.1 이상의 버전을 권장합니다. 그러나 유니코드를 지원하지 않는 MySQL이라도 3.23 이상의 버전이면 무리없이 설치 및 사용하실 수 있습니다.
   * 현재 IIS는 지원하지 않습니다.(추후지원예정)
* 웹호스팅은 일반 사용자가 직접 서버를 설치·관리하기가 어렵기 때문에, 사람들에게 가입 신청을 받아 여러 서버를 두고 각각에 여러 명의 사용자에 대한 계정을 만들어서 설치·관리를 대행해주는 서비스입니다. (보통 Linux 운영체제로 서비스되며, telnet/ssh 등의 shell 접속, ftp 접속 및 호스팅 홈페이지를 통한 관리자 기능 등이 제공됩니다) 이러한 서비스에는 여러 종류가 있으나, 현재 태터&컴퍼니에서는 직접 호스팅 서비스를 하고 있지 않습니다. 텍스트큐브를 사용하기 위해서는 MySQL 3.23 이상, PHP 4.3.0 이상이 지원되어야 하며, Apache에 mod_rewrite / mod_alias가 설정되어 있어야 합니다. [웹호스팅 선정기준](http://tattertools.com/ko/start/start03.php)
* 웹 계정에서 위의 사항을 지원하지 않는다면 설치를 진행할 수 없습니다. 따라서 호스팅 서비스 회사, 혹은 웹 서버의 관리자에게 직접 문의하셔서 문제를 해결하셔야 합니다.
* 별도의 계정을 구하지 못하셨다면, 텍스트큐브 홈페이지의 유저란에서 제공되는 '호스팅'게시판을 이용해보시는 것도 좋습니다. 호스팅은 테터툴즈의 홈페이지 유저 페이지 상단에서 제공되고 있습니다. 여기에는 현재 무료로 제공되고 있는 계정에 대한 정보와 함께, 테터툴즈를 지원하고 있는 웹호스팅 정보를 알려드리고 잇습니다. [호스팅 바로가기](http://www.tattertools.com/ko/agency/hosting.php)

# *텍스트큐브 다운로드*
 [텍스트큐브](http://www.textcube.org/download)

# *텍스트큐브 업로드하기*
## zip파일 - FTP(브라우저/Filezilla)를 이용
[[Image(http://help.tattertools.com/ko/images/1/11/Setp_fileupload01.gif)]]

## tar파일 - telnet/ssh를 이용
FTP 프로그램을 이용하여 [다운](http://www.textcube.org/download/)받은 파일을 서버에 올립니다.  예시에서는 "textcube-1.5.4-expansion.tar.gz"파일을 이용합니다. 

[[Image(http://help.tattertools.com/ko/images/4/40/Install_ssh_1.gif)]]

ssh, 또는 telnet 프로그램을 이용하여 서버에 접속한 후, 위와 같이 올린 파일의 압축을 풀어 줍니다. 

tar -zxvf textcube-1.5.4-expansion.tar.gz

[[Image(http://help.tattertools.com/ko/images/6/68/Install_ssh_2.gif)]]

위와 같이 tc 폴더가 생성됐음을 확인할 수 있습니다. 

[[Image(http://help.tattertools.com/ko/images/b/be/Install_ssh_3.gif)]]

권한을 변경을 해줍니다. 

	
	chmod 777 .
	chmod 777 ./tc/skin
	

이제 다음 단계로 넘어갑니다.

# *단일/다중 사용자 설치*
## 단일 사용자 설치
*텍스트큐브가 업로드 된 폴더/setup.php_' 로 접속하여, 설치 목록 중 "'''새로운 텍스트큐브를 설정합니다'''"를 선택하여 진행합니다. '_설치 과정의 5단계*에서 단일과 다중의 설정을 할 수 있습니다.
:[[Image(http://help.tattertools.com/ko/images/a/ab/Setup01.gif)]]
:[[Image(http://help.tattertools.com/ko/images/4/47/Setup02.gif)]]

[단일사용자 설치 매뉴얼 보기](http://manual.tattertools.com/ko/wiki/설치하기/단일사용자)

## 다중 사용자 설치
* 다중사용자란?
   * 하나의 도메인을 가지고 여러 사용자가 텍스트큐브를 이용할때 사용합니다. 예를들어 학교(school.co.kr) 에 테터툴즈를 설치하고 학생들마다 블로그를 하나씩 주고 싶을때 school.co.kr/stud1 , school.co.kr/stud2 ... 블로그식별자 stud1, stud2와 같은 이름으로 여러사용자가 텍스트큐브를 이용할수 있습니다. 
   * 호스팅의 계정에 따라 DNS와 path를 동시에 지원하는 경우와 path만 지원하는 경우가 있습니다.

[[Image(http://help.tattertools.com/ko/images/4/46/Setup03.gif)]]

[다중사용자 설치 매뉴얼 보기](http://manual.tattertools.com/ko/wiki/설치하기/다중사용자)

## 설치 영상
[설치 안내 동영상 매뉴얼 보기](http://help.tattertools.com/ko/images/9/91/Setup01.swf)

# *텍스트큐브 재 설정*
## 텍스트큐브 재 설정
* 텍스트큐브는 아래와 같은 증상이 발생하거나, 새로운 설정을 필요로 할 때 재 설정을 할 수 있습니다.
   * 특정 오류 로 블로그에 접속이 불가능하거나 텍스트큐브 환경설정 파일에 오류가 발생한 경우
   * 도메인을 변경한 경우
   * 단일 블로그 설정과 다중 블로그 설정을 변경할 경우

* *텍스트큐브가 업로드 된 폴더/setup.php_' 로 접속하여, 설치 목록 중 "'_텍스트큐브를 다시 설정합니다*"를 선택하여 진행합니다.
   * 이때, *텍스트큐브가 설치된 폴더/config.php 파일을 삭제*하여야만 재 설정이 가능합니다.

## 설치 영상
[ 텍스트큐브 재 설정 동영상 매뉴얼 보기](http://help.tattertools.com/ko/images/b/bb/Setup02.swf)

# *텍스트큐브 삭제*
## 텍스트큐브 삭제
* 텍스트큐브는 한 계정에 _물리적인 여러개의 텍스트큐브를 설치시_ DB에 설정된 테이블을 삭제할 수 있는 방법을 제시합니다.
* *물리적인 여러개의 텍스트큐브를 설치*는 다중 설치와는 다릅니다.
* 텍스트큐브의 다중설치는 *하나의 텍스트큐브 프로그램_'을 이용하여 다중의 블로그를 개설하여 사용하게 할 수 있게끔 하며, 물리적인 설치는 '_한 계정에 여러개의 텍스트큐브 프로그램*을 폴더를 달리하여 업로드후 설치하여 사용하는 것을 말합니다.
   * 텍스트큐브 다중설치 - MultiBlog *by* 1 Tattertools
   * 물리적 텍스트큐브 설치 - MultiBlog *by* Multi Folder Tattertools

## 설치 영상
[ 텍스트큐브 삭제 동영상 매뉴얼 보기](http://help.tattertools.com/ko/images/e/e3/Setup03.swf)

# *텍스트큐브 관리자 로그인*
텍스트큐브 로그인은 대부분의 스킨에서는 관리자 혹은 로그인 이란 이름또는 버튼으로 존재합니다. 하지만 다른방법으로는 단축키 Q 키로 관리자 페이지로 들어갈수있으며 로그인 유지시간이 1시간입니다. 로그인 유지시간을 증가 혹은 감소를 시키기 위해서는 환경설정 파일 (config.php)에서 


	
	 $service['timeout'] = 3600;
	


3600 부분을 조절해주시면됩니다.(초단위) (+ TatterTools 1.0.5)
