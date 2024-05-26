
<br/>
<br/>
<br/>

## 1. Fork 하기
(copy the main branch only 체크 해제하고 fork)
<br/>
<br/>

<img src="https://github.com/forStudyingJavaScript/coding-test/assets/154623483/558fbedb-7c1b-4cc6-be27-04955e1a926e" width="50%">

<br/>
<br/>

<img src="https://github.com/forStudyingJavaScript/coding-test/assets/154623483/5602fe1f-c82d-4695-ab2f-281783e01b9a" width="50%">


<br/>
<br/>
<br/>

## 2. 작업할 폴더 만들어서, 아래 명령어 입력하기

```javascript
// 저장소 clone 및 upstream 연결

git clone url(포크해온레포주소)  
// 이렇게 뒤에 아무것도 없이 url만 입력하면 repo이름으로 폴더가 생성되는데요 
// 그 폴더로 이동해서 아래 따라서 진행해주시면됩니다 (cd ./coding-test로 이동해도 되고 아예 폴더 다시 여서도 됩니다)

git remote add upstream url(organization레포 주소) 
// organization repo와 fork해온 repo를 연결

git remote -v
// 연결된 저장소 리스트 확인(동기화여부 확인) 

git checkout 본인이름
```

```javascript
git branch week1
git checkout week1

(문제파일 생성해서 문제풀기...)

git add . 

git commit -m "week1" 
// 커밋메세지작성

git push origin week1 
// 포크해온 레포지토리의 week1에 push한다는 의미
```


<br/>
<br/>
<br/>

## 3. upstream repo에 merge된 후, 다음 주 코드문제 풀 때,

```javascript
git checkout 본인이름 
// 본인이름브랜치로 변경합니다(전에 작업했던 week ~ 브랜치에서 pull받으면 안돼요)

git pull upstream 본인이름 
// upstream(위에서 연결한 organization 레포)에서 지난번 PR이 합쳐진 상태의 본인이름 브랜치를 pull해옵니다

git push origin 본인이름

(이후 똑같이 작업)
```

```javascript
(현재 브랜치 확인 후, 본인이름 branch가 아니면) git checkout 본인이름
git branch week2
git checkout week2

(문제파일 생성해서 문제풀기...)

git add . 
git commit -m "week2" : 커밋메세지작성
git push origin week2 : 포크해온 레포지토리의 week2에 push한다는 의미입니다
```


<br/>
<br/>
<br/>

## 4.PR 등록

스크린샷처럼 PR시 base repo 본인이름 해주시고 
pr등록하신뒤에 오른쪽에 있는 리뷰어 설정해주시면 되어요 🫨

<img src="https://github.com/forStudyingJavaScript/coding-test/assets/154623483/bee8631e-81d3-410f-80ad-ee5aa9f620a1" width="50%">
<img src="https://github.com/forStudyingJavaScript/coding-test/assets/154623483/c83859c3-eb2c-4a95-aac0-cc40821ba5b4" width="50%">


<br/>
<br/>
<br/>


## 5. 코드리뷰

<img src="https://github.com/forStudyingJavaScript/coding-test/assets/154623483/a9a24c04-2a83-40dd-b216-71dad40e1cdb" width="50%">
<img src="https://github.com/forStudyingJavaScript/coding-test/assets/154623483/5ab6a995-9b1c-4b2b-aff0-1ba707284a24" width="50%">
<img src="https://github.com/forStudyingJavaScript/coding-test/assets/154623483/ec3f6b2e-ab25-4b8c-b079-654a95a2f50b" width="50%">


