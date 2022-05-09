## Functions

* #### readMovie
```
void readMovie(Movie m){
    printf("%3s %7s %7s %7d %7s\n", m.name, m.gamdog, m.type, m.c, m.intro);
}
```
* #### listMovie
```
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
* #### createMovie
```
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
* #### updateMovie
```
int updateMovie(Movie *m) {
    // createMovie와 동일

    printf("=> 수정됨!\n");
    return 0;
}
```
* #### deleteMovie
```
int deleteMovie(Movie *m){
    m->c=-1;
    printf("==> 삭제됨!\n");
    return 0;
}
```
* #### selectDataNo
```
int selectDataNo(Movie *m, int count) {
    int no;
    listMovie(m, count);
    printf("번호는 (취소 :0)? ");
    scanf("%d", &no);
    return no;
}
```
* #### selectMenu
```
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

- result image    
<img width="50%" src="https://user-images.githubusercontent.com/103708164/167405844-2ca44aca-8dc3-4305-a9b9-1c7445bd82e4.png">      
<img width="50%" src="https://user-images.githubusercontent.com/103708164/167405848-aa75fe2e-7cdc-4d04-a171-cc3320fb86b2.png">