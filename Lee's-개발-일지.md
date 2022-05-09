## Functions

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

* Result Image    
<img width="50%" src="https://user-images.githubusercontent.com/103708164/167405844-2ca44aca-8dc3-4305-a9b9-1c7445bd82e4.png">      
<img width="50%" src="https://user-images.githubusercontent.com/103708164/167405848-aa75fe2e-7cdc-4d04-a171-cc3320fb86b2.png">