### 📌 JWT 토큰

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

#### Code

패키지 설치
```py
pip install pyjwt
```

페이로드 구성
- 보통 사용자를 식별할 수 있느 값과 권한, 토큰의 만료기한을 설정한다.
- 노출되고 괜찮은 데이터만을 보관해야 한다. 페이로드 부분은 인코딩 될 뿐 암호화되는 것이 아니다.
```py
payload = {
    "user_id":id,
    "name":name,
    "exp": datetime.utcnow() + timedelta(seconds=60 * 60 * 24) # 하루동안 유효한 토큰 
}
```

토큰 생성
```py
token = jwt.encode(payload, JWT_SECRET, algorithm='HS256')
```

쿠키에 담아 클라이언트에게 전달 후 redirect 처리
```py
response = make_response(redirect('/'))
response.set_cookie('mytoken', token)
return response
```

토큰검증
```py
def verify_token(mytoken):
    # 인코딩 된 토큰의 payload 부분 디코딩
    token = jwt.decode(mytoken, JWT_SECRET, algorithms=['HS256'])
    
    [ 페이로드 부분으로 해당 토큰에 담긴 사용자의 정보가 유효한지 확인 ex) DB조회 ]

    return user
```