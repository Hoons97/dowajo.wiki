## API
|종류|주소|설명|
|---|-----|---|
|**POST**|/api/user/register|사용자 회원가입|
|**POST**|/api/counselor/register|상담자 회원가입|
|**GET**|/api/check_ID/{ID}|아이디 중복 여부 확인|
|**POST**|/api/login|로그인|
|**POST**|/api/counselor/img|상담자 사진 업로드|

## 확인용 API
|종류|주소|설명|
|---|-----|---|
|**GET**|/api/user|모든 사용자 정보를 반환|
|**GET**|/api/counselor|모든 상담자 정보를 반환|
|**GET**|/api/user/{ID}|ID에 해당하는 사용자 객체 반환|
|**GET**|/api/counselor/{ID}|ID에 해당하는 상담자 객체 반환|
   
---
### 사용자 회원가입 
**POST** /api/user/register
Request parameters
|Parameter|Type|Description|
|---|-----|---|
|email|string(50)|사용할 이메일 ID|
|password|string|비밀번호|
|name|string(50)|이름|
|nickname|string(50)|별명|
|birth|string(Date)|생년월일|
|phonenum|string(15)|전화번호|

성공 시
```json
{
"status" : true
}
```
실패 시
```json
{
"status" : false,
"code" : 3,
"description" : "wrong Email"
}
```
---
### 상담자 회원가입 
**POST** /api/counselor/register
Request parameters
|Parameter|Type|Description|
|---|-----|---|
|email|string(50)|사용할 이메일 ID|
|password|string|비밀번호|
|name|string(50)|이름|
|nickname|string(50)|별명|
|birth|string(Date)|생년월일|
|phonenum|string(15)|전화번호|
|field|string(ENUM: 학업, 진로, 건강, 심리, 법률, 투자, 기타)|분야|
|intro|string|자기 소개|
|url|string(200)|저장된 프로필 사진의 url|


성공 시
```json
{
"status" : true
}
```
실패 시
```json
{
"status" : false,
"code" : 2,
"description" : "wrong password"
}
```
---
### 로그인 
**POST** /api/login
Request parameters
|Parameter|Type|Description|
|---|-----|---|
|id|string|사용할 이메일 ID|
|pwd|string|비밀번호|

성공 시
```json
{
"status" : true,
"userID" : "wkdtmdgnsqn@naver.com",
"type" : "user"
}
```
실패 시
```json
{
"status" : false,
}
```
---
### 아이디 중복 확인 
**GET** /api/check_ID/{ID}   
ID 존재 시
```json
{
"exist" : true,
 "type" : "counselor"
}
```
ID 없을 시
```json
{
"exist" : false
}
```

### 상담자 사진 업로드
**POST** /api/counselor/img 
Request parameters (Form Data)
|Parameter|Type|Description|
|---|-----|---|
|img|File(image)|상담사의 프로필 사진|

성공 시 Status==200
{url : 저장된 사진의 주소}
```json
{
"url" : "/img/free-icon-servers-6224001682358060905.png",
}
```

실패 시 Status!=200
```text
에러 이름 : 에러 설명
```