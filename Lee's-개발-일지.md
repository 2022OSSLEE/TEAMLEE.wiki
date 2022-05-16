# Functions

* #### readMovie
```C
void readMovie(Movie m){
    printf("%3s %7s %7s %7d %7s\n", m.name, m.gamdog, m.type, m.c, m.intro);
}
```
> 영화 하나를 읽어오는 함수.     
>  
> 출력하는 영화 정보의 순서는   
> 
> 영화 제목 / 감독 / 장르 / 제작국가 / 한줄평   
>
> 이다.   
>
> return값 : X (void)
* #### listMovie
```C
void listMovie(Movie *m,int count){
    printf("\nNo. Name    director   장르   제작국가  한줄평\n");
    printf("================================\n");
    for(int i=0; i<count; i++){
        if( m[i].c == -1 ) continue;
        printf("%2d.", i+1);
        readMovie(m[i]);
    }
    printf("\n");
}
```
> 저장된 영화 리스트를 출력하는 함수.     
>  
> 출력하는 영화 정보의 순서는   
> 
> 영화 제목 / 감독 / 장르 / 제작국가 / 한줄평   
>
> 이다.   
>
> return값 : X (void)
> 
>listMovie 함수 안에 readMovie 함수가 구현돼 있다.
* #### createMovie
```C
int createMovie(Movie *m) {
    printf("제목: ");
    getchar();
    fgets(m->name, SIZE, stdin);
    m->name[strlen(m->name) - 1] = '\0';
    printf("감독: ");
    fgets(m->gamdog, SIZE, stdin);
    m->gamdog[strlen(m->gamdog) - 1] = '\0';
    printf("장르: ");
    fgets(m->type, SIZE, stdin);
    m->type[strlen(m->type) - 1] = '\0';
    printf("제작국가(1: 한국영화 2: 외국영화) : ");
    scanf("%d", &m->c);
    printf("한줄평: ");
    getchar();
    fgets(m->intro, 10000, stdin);
    m->intro[strlen(m->intro) - 1] ='\0';

    printf("=>추가됨!\n");

    return 1;
}
```
> 영화 하나를 추가하는 함수.     
>  
> 입력 받는 영화 정보의 순서는   
> 
> 영화 제목 / 감독 / 장르 / 제작국가 / 한줄평   
>
> 이다.   
>
> return값 : count+1을 위해 1을 리턴.
* #### updateMovie
```C
int updateMovie(Movie *m) {
    // createMovie와 동일

    printf("=> 수정됨!\n");
    return 0;
}
```
> 하나의 영화 정보를 수정하는 함수.   
>  
> 입력받는 정보의 순서는 createMovie와 같다.   
> 
> return값 : count에 변화가 없으므로 0을 리턴.
* #### deleteMovie
```C
int deleteMovie(Movie *m){
    m->c=-1;
    printf("==> 삭제됨!\n");
    return 0;
}
```
> 영화 하나를 삭제하는 함수.     
>  
> 삭제하는 동작은   
> 
> 삭제할 영화의 no.을 입력 받아서 삭제함. 
>
> return값 : 0을 리턴.
* #### selectDataNo
```C
int selectDataNo(Movie *m, int count) {
    int no;
    listMovie(m, count);
    printf("번호는 (취소 :0)? ");
    scanf("%d", &no);
    return no;
}
```
> 수정 or 삭제할 영화 번호를 묻는 함수.   
> 
> 사용자로부터 번호를 입력받고 (취소할 시 0),
>
> 입력받은 번호를 return 한다.   
* #### selectMenu
```C
int selectMenu(){
    int menu;
    printf("\n*** 나만의 영화첩 ***\n");
    printf("1. 조회\n");
    printf("2. 추가\n");
    printf("3. 수정\n");
    printf("4. 삭제\n");
    printf("0. 종료\n\n");
    printf("=> 원하는 메뉴는? ");
    scanf("%d", &menu);
    return menu;
}
```
> 수행할 작업 번호를 묻는 함수.   
> 
> 작업 번호를 사용자로부터 입력받고,   
> 
> 입력받은 번호를 return 한다.

* #### savaData
```C
void saveData(Movie *m, int count) {
    FILE *fp;
    fp = fopen("movie.txt", "wt");

    for(int i=0; i<count; i++) {
        if(m[i].c == -1) continue;
        fprintf(fp, "%s %s %s %d %s\n", m[i].name, m[i].gamdog, m[i].type, m[i].c, m[i].intro);
    }
    fclose(fp);

    printf("=> 저장됨!\n");
}
```
> 추가한 영화 정보를 txt 파일로 저장하는 함수.   
> 
> movie.txt 파일로 저장한다.    

* #### loadData
```C
int loadData(Movie *m){
        int count = 0;
        FILE *fp;

        fp = fopen("movie.txt", "rw");
        int i;
        for(; i<100; i++){
                fscanf(fp,"%s",m->name);
                if(feof(fp)) break;
                fscanf(fp,"%s",m->gamdog);
                fscanf(fp,"%s",m->type);
                fscanf(fp,"%d",&m->c);
                fscanf(fp,"%s",m->intro);

        }
        fclose(fp);

        printf("=> 로딩 성공!\n");
        return count;
}
```
> movie.txt에 저장된 영화를 로드하는 함수

> movie.txt에 저장된 영화 목록들을 실행파일 실행 직후, 

> 모두 출력한다.

> 로딩 성공! 메세지 출력

* #### searchMovie
```C
void searchMovie(Movie *m, int count) {
        int* scnt = 0;
        char search[100];

        printf("검색할 영화제목은? ");
        getchar();
        fgets(search, 100, stdin);
        search[strlen(search) - 1] = '\0';

        printf("==================================\n");
        for(int i=0; i<count; i++) {
                if(m[i].c == -1) continue;
                if(strstr(m[i].name, search)) {
                        printf("%2d", i+1);
                        readMovie(m[i]);
                        scnt++;
                }
        }
        if(scnt == 0) printf("=> 검색된 데이터 없음!");
        printf("\n");
}
```
> 영화 제목을 검색하는 함수.
>
> 영화 제목을 사용자로부터 입력받고,
> 
> 해당되는 영화가 있으면 모두 출력한다.
>
> 없을 경우 (scnt == 0) : "검색된 데이터 없음!" 출력



# RESULT 


## Result Image for Lab11
<img width="50%" src="https://user-images.githubusercontent.com/103708164/167405844-2ca44aca-8dc3-4305-a9b9-1c7445bd82e4.png">      
<img width="50%" src="https://user-images.githubusercontent.com/103708164/167405848-aa75fe2e-7cdc-4d04-a171-cc3320fb86b2.png">


## Result Image for Lab12
**로딩 및 추가**
>> <img width="271" alt="로딩 및 추가" src="https://user-images.githubusercontent.com/103708164/168578922-972bd863-c49d-4c15-ab70-ac8b980dc3e3.png">


**조회 및 수정**
>> <img width="389" alt="조회 및 수정" src="https://user-images.githubusercontent.com/103708164/168578953-907c57e9-434f-459d-a7d7-ae9310a0847a.png">


**저장, 삭제, 검색, 종료**
>> <img width="391" alt="저장 삭제 검색 종료" src="https://user-images.githubusercontent.com/103708164/168578994-012d91da-4c7a-4eda-9f7c-eede8e061362.png">


**movie.txt 내용**
>> <img width="295" alt="movie" src="https://user-images.githubusercontent.com/103708164/168579025-10b1d509-6989-4017-b242-4e691c401149.png">

