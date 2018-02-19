# Welcome to the jquery-simple-carousel wiki!

제이쿼리를 이용한 간단한 슬라이더 플러그인과 한글로 된 문서를 작성하려고 합니다.<br />
현재는 간단하게 구동만 하고 있는 코드가 bower에 jquery-simple-carousel로 등록이 되어 있는 상태입니다.<br /><br />
소위 롤링배너라는 슬라이더 플러그인은 개발 경험이 조금이라도 있으면 누구나 쉽게 구현할 수 있는 로직입니다.
그럼에도 불구하고 오픈소스로 이미 공개가 되어 있는 것들을 주로 차용하시는 분들이 많은데요.
그 때마다 많은 질문들이 생겨납니다. 로직 변경이나 디자인 변경이나 기타 로직 변경에 필요한 API문서들에 대한 것들이 대부분입니다.
그만큼 기존 오픈 소스에 대해서 사용하기 어려운 점이 있다는 것인데요. 데모도 충분치 않고 사용법에 대한 친절한 설명도 영어로 되어 있으서 허들이 있습니다. 이와 같은 점에 착안하여 
가벼운 코드로 구동이 되지만 꼭 필요한 기능은 다 있고, 보기 좋은 한글로 된 문서가 제공되는 플러그인이 없을까 생각하던 끝에 이와 같이
오프소스 형식으로 플러그인을 제작하게 되었습니다.<br />
관심있으신 분들은 누구든지 참여바랍니다. <br />어떤 것이든 질문이 있으시면 아래 메일 주소로 연락주세요.<br />
[j.lee@jcorporationtech.com](j.lee@jcorporationtech.com)
<br /><br />
* 플러그인명 : jquery-simple-carousel
* 현재버전 : 1.0.0 | prerelease된 상태
* 현재 구현된 옵션 사항은 아래와 같습니다.
* 추가 구현될 옵션은 JS코드 혹은 [Project ToDo 리스트](https://github.com/JJ81/jquery-simple-carousel/projects/1)를 참고하세요.
```
$('.carousel-container').SimpleCarousel({
    slide : '.carousel-slide'
    ,btnPrev : '.carousel-btn-prev'
    ,btnNext : '.carousel-btn-next'
    ,navigation: true
    ,pagination : true
    ,bulletClassName : 'bullet'
    ,clickableBullet : true
    ,speed: 800
    ,autoPlay : true
    ,delay : 5000
    ,effect : 'fade'
    ,stopOnInterrupt : true
});
```