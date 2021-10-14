## 소개

## 📌 기술 (인증)

### JWT 토큰
#### 토큰 기반 인증 방식
- 인증에 성공한 사용자에게 만료시간과 공개되도 괜찮은 사용자 정보를 포함하는 토큰을 발급하고 사용자는 헤더 또는 쿠키에 발급된 토큰을 포함해서 서버로 전송하여 인증을 수행하는 방식이다.
- 토큰에 담긴 사용자의 정보로 DB를 조회하여 유효한 토큰인지 검증했다.

#### 토큰 인증 방식
- 현재는 발급한 jwt 토큰을 쿠키에 담아 전달하는 방식을 사용 중이다. 
- 쿠키가 탈취당할 수 있는 보안상의 문제가 있기 때문에 토큰 만료기간을 짧게 주고자 한다. 
  하지만 만료기간을 너무 짧게 준다면 ux 관점에서 좋지 않다. 사용자가 너무 잦은 인증을 수행해야 한다.
- `Refresh Token`을 사용해서 `Access Token`을 재인증 없이 발급받는 방향으로 개선 예정이다. (`flask-jwt-extended` 사용 예정)

#### 토큰 만료 
- JWT의 등록된 클레임인 `exp`를 사용한다.

### OAuth2 (소셜 로그인) 사용이유
- 우리 서비스는 특별한 회원의 정보가 필요한 것이 아닌 본인인증이 필요한 서비스이다.
- 추가적인 사용자 정보를 필요로 하지 않는다면 UX 관점에서 소셜 로그인이 더 효과적이라 판단됐다.

***

## 📌 기술 (랜더링 기술)

#### CSR (Client-Side-Rendering)
- 처음 페이지가 로딩될 때 서버에서 정적 리소스를 모두 받아오고 이후 요청이 있을 때마다 javascript를 통해 동적으로 데이터를 요청하고 랜더링하는 방식이다.
- 가장 큰 특징으로 깜빡거림(새로고침)을 최소화할 수 있다는 것이다. 즉 좋은 UX를 제공할 수 있다.

#### SSR (Server-Side-Rendering)
- 서버측에서 데이터를 포함한 모든 처리를 마치고 view를 서버측에서 만들어서 클라이언트로 내려주는 방식이다.
- 이번 프로젝트에서 사용한 `Flask`의 경우 대표적으로 `Jinja2` 템플릿을 이용해서 view를 구성한다.
- 서버 쪽으로 어떤 요청이 있을 때마다 서버는 해당 요청을 처리하고 새로운 view를 랜더링해주기 때문에 깜빡거리게 된다. (새로고침)
- CSR과 대비되는 장점으로는 CSR에 비해 처음 페이지가 로딩될 때 다운받아야 할 정적 리소스가 적으므로 초기 로딩속도가 빠르다는 것이다.

## 기능

# Front-end

## 📌Bulma
- Bulma의 드롭다운 메뉴 사용법  
HTML
```html
<div onclick="dpmenu()" class = "dropdown" >
    <div class="dropdown-menu" id="dropdown-menu3" role="menu">
        <div class="dropdown-content">
            <a href="#" class="dropdown-item">
                Home메뉴
            </a>
        </div>
    </div>
</div>
```
javascript
```javascript
function dpmenu(){
    if($(".dropdown").hasClass("is-active"))
    {
        $(".dropdown").removeClass("is-active")
    }
    else
    {
        $(".dropdown").addClass("is-active")
    }
}
```

## 📌Ajax

## 📌 Jquery

# AWS

## EC2 접속하기
```bash
ssh -i 키페어 ubuntu@AWS에적힌아이피
```

## nobup 설정
SSH 접속을 끊어도 서버가 계속 돌게 하기
```bash
nohup python app.py &
```
서버 종료하기
```bash
# 아래 명령어로 미리 pid 값(프로세스 번호)을 본다
ps -ef | grep 'app.py'

# 아래 명령어로 특정 프로세스를 죽인다
kill -9 [pid값]
```
