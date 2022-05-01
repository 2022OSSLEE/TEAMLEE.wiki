#**Topic**

_영화 정보 관리 프로그램_
영화 제목, 장르, 감독, 한줄평 등 영화 정보를 관리하는 프로그램 

##함수 기능 설명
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


