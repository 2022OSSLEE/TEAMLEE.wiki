# TEAMLEE
<img width="663" alt="스크린샷 2022-05-01 19 28 17" src="https://user-images.githubusercontent.com/103708164/166142064-2121ba49-6cf4-41cd-90e9-8798807978f3.png">
&nbsp;

## Topic    
영화 정보 관리 프로그램    

## Introduction      
<span style="color: #808080">영화 제목, 장르, 감독, 제작국가, 한줄평 등의 영화 정보를 관리하는 프로그램이다.</span>    
&nbsp;
> *기억하고 싶은 영화를 기록하는 나만의 영화첩*    
> 
> *잊고 싶지 않은 영화를 영원히 기억하고 싶다면,*    
> *보고 싶었던 영화를 기록하고 싶다면,*    
> *나만의 영화첩을 이용해보세요.*     

&nbsp;

## 함수 기능 설명    
createMovie(Movie *m); // 영화 정보 추가    
readMovie(Movie m); // 하나의 영화 정보 출력    
updateMovie(Movie *m); // 영화 하나 수정    
deleteMovie(Movie *m); // 영화 하나 삭제    
selectMenu() // 메뉴 선택    
listMovie(Movie *m, int count); // 모든 영화 출력    
selectDataNo(Movie *m, int count); // 번호 선택    
saveData(Movie m[], int count); // 영화 저장하기    
loadData(Movie *m); // 저장된 영화 불러오기    
searchMovie(Movie *m, int count); // 영화 검색    

&nbsp;
## 개발환경 및 언어    
*개발환경* : Github / git / vscode    
*언어* : C언어 / markdown     

&nbsp;
## 팀소개 및 팀원이 맡은 역할    
*팀명* : TEAM_LEE    
*팀원 소개*       
```
member1
  이성희 #매력포텐#분위기부자#양파같은     
  [전산전자공학부 / 21학번 / torrey RC ]   
```
```
member2     
  이예린 #사랑스러운#귀여운데#예쁜     
  [전산전자공학부 / 21학번 / kuyper RC ]    
```

## 담당한 함수    
```C
1. 이성희
    readMovie // 하나의 영화 정보 조회
    listMovie // 영화 목록 조회
    deleteMovie // 영화 정보 삭제
    loadData // 저장된 영화 정보를 로드하는 함수

2. 이예린
    createMovie // 영화 정보 추가
    updateMovie // 영화 정보 수정
    selectDataNo // 수정/삭제할 영화 번호 묻기
    selectMenu // 작업 번호 묻기
    savaData // 영화 정보 저장
    searchMovie // 영화 제목 검색
```
