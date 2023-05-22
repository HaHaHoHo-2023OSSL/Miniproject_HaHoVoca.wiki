## 프로젝트 구조체<br>

```c
typedef struct{
    char word[30];
    char meaning[30];
} Voca;

typedef struct{
    int id;
    int index;
    int score;
    char *filename;
    Voca *voca[50];
} User;
```
<br>

## 프로젝트 함수 목록<br>

```c
int addWord(Voca *v);
void readWord(Voca v);
void listWord(Voca *v[], int index);
int updateWord(Voca *v);
int deleteWord(Voca *v);

int selectMenu_1();
int selectMenu_2();
int selectDataNo(Voca *v[], int index);
void searchName(Voca *v[], int index);

int quiz1 (Voca *v[], int index, User *temp);
int quiz2 (Voca *v[], int index, User *temp);
int quiz3(User *temp);
int quiz4(User *temp);
void todayWord();
void rank(User *temp);

int signUp(User *u[], int user_index);
int logIn(User *u[], int user_index, User **temp);
void saveData(Voca *v[], int index, User *temp);
int loadData(Voca *v[], User *temp);
int loadUserData(User *u[]);
```

<br>

## 프로젝트 기능 설명<br>

### 0-1. 로그인 메뉴 화면<br>
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/127426156/b4965fbd-6f4f-426a-980a-e9d9c30eaf0d)<br>
 : 로그인 메뉴 화면입니다. 회원가입과 로그인 기능을 실행할 수 있습니다. 0을 입력하면 프로그램이 종료됩니다.   
<br>
### 0-1-1. 회원가입 화면<br>
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/127426156/95f6a78e-b766-45e5-aeb6-287e7b576f37)<br>
 : 회원가입 화면입니다. 학번을 입력하여 회원가입을 할 수 있습니다. 회원가입을 완료하면 자동으로 users.txt 파일에 학번이 추가되어 저장됩니다.   
이후에 프로그램을 종료하고 다시 실행했을 때 똑같은 학번으로 회원가입을 할 필요없이 바로 로그인할 수 있습니다.    
<br>   

### 0-1-2. 로그인 화면<br>
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/127426156/dc0c63e1-9fbe-45af-82cf-23d69da084be)<br>
 : 로그인 화면입니다. 등록이 되어있는 학번을 입력하면 로그인에 성공합니다.   
-1를 입력하면 로그인 메뉴로 다시 돌아갈 수 있습니다.   
등록이 되지 않은 학번을 입력할 경우 다시 로그인하라는 메세지와 함께 로그인에 실패합니다.   
   
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/127426156/122fc940-3218-4028-b223-7c8b307e2cac)<br>
<br>

### 0-2. 메인메뉴 화면<br>
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/130718216/4a2f191c-1e44-4ddc-b326-934451a2da72)<br>
 : 메인메뉴 화면입니다. 로그아웃을 제외한 총 10가지의 메뉴로 구성되어 있습니다.   
메인메뉴 화면에 들어오면, 로그인된 학번에 해당되는 단어장 파일을 읽어옵니다.   
단어장 파일이 이미 존재하는 경우라면, 바로 조회가 가능합니다.   

---

### 1. 영단어 리스트 조회 기능<br>
 : 추가하거나 로드된 영어 단어를 확인 할 수 있습니다.<br><br>
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/130718216/526f0fef-44ab-434c-8642-2307945840c2)
<br>
<br>

### 2. 영단어 추가 기능<br>
 : 자신의 단어장에 새로운 영어 단어를 추가 할 수 있습니다.<br><br>
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/130718216/82236ae1-d280-45a7-9a28-9ad1d06bfc70)
<br>
<br>

### 3. 영단어 수정 기능<br>
 : 추가한 영어 단어에서 오류나 오타 발생 시 수정할 수 있습니다.<br><br>
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/130718216/80ef05ca-c625-408b-8c43-03c4ba469ae1)
<br><br>
수정 후 조회<br><br>
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/130718216/544975ea-5352-4323-85e1-89f775e7781c)
<br>
<br>

### 4. 영단어 삭제 기능<br>
 : 충분히 암기가 끝난 영어 단어를 제거합니다.<br><br>
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/130718216/8e82fdf6-302b-4bbc-b802-5742b60079cb)
<br>

---

### 5. 단어 검색 기능<br>
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/127426156/8b8c0887-c10b-4cbe-b5bc-f0bc5a3613bc)<br>
 : 단어장에서 단어를 검색하여 조회할 수 있습니다.   
<br>

### 6. 단어장 저장 기능<br>
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/127426156/0d5c5877-2457-4cfe-95c0-75f6cb531bc8)<br>
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/127426156/ed7c6979-93eb-4a92-89cb-29977484f761)<br>
 : 현재까지 추가된 단어장을 파일에 저장할 수 있습니다. 파일의 이름은 [학번.txt]로 자동생성됩니다.   
또한 파일 저장 시 계정의 score 값을 파일 가장 첫번째 줄에 저장합니다.   
<br>
<br>

### 7. 단어장에서 추출한 영어 단어 퀴즈 기능<br>
 : 단어장에 추가한 영어 단어를 기반으로 영한/ 한영 퀴즈를 냅니다.<br>
1번을 누르면 영어 단어를 보고 한글 뜻을 맞추는 퀴즈를, 2번을 누르면 한글 뜻을 보고 영어 단어를 맞추는 퀴즈를 할 수 있습니다.<br>
<br>
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/130718216/741c5cc9-d300-4ebb-9df7-35637d6fdee7)
<br><br>
오답 시<br><br>
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/130718216/40d17482-2132-410d-a2ce-a56b9075fe8c)
<br>
<br>

### 8. 데이터에서 추출한 영어 단어 퀴즈 기능<br>
 : database.txt 파일에 존재하는 어려운 영어 단어를 기반으로 영한/한영 퀴즈를 냅니다.<br>
1번을 누르면 영어 단어를 보고 한글 뜻을 맞추는 퀴즈를, 2번을 누르면 한글 뜻을 보고 영어 단어를 맞추는 퀴즈를 할 수 있습니다.<br>
<br>
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/130718216/19b371a3-4716-4bd9-ab1b-68befb37139a)
<br>
<br>

### 9. 오늘의 단어 기능<br>
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/127426156/5758ebcb-2891-4c3d-9e4c-6717a2cc1e51)<br>
 : database.txt 파일에 있는 단어들 중에서 하나를 랜덤으로 선택하여 단어와 뜻을 함께 보여줍니다.    
이 기능을 통해 하루동안 암기할 단어를 결정할 수 있습니다.
<br>
<br>

### 10. 랭크 확인 기능<br>
![image](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/assets/127426156/b57a0a67-cda8-4ced-a949-e50f5b218f19)<br>
 : 현재 자신의 랭크를 확인할 수 있습니다. 랭크는 계정의 score 값에 따라 결정됩니다.    
예를 들어 score이 100점 이상이라면, 가장 높은 랭크인 [챌린저] 입니다.   
퀴즈 기능을 통해 문제를 맞추면 점수를 1점씩 얻을 수 있습니다.    
     
[돌아가기](https://github.com/HaHaHoHo-2023OSSL/Miniproject_HaHoVoca/wiki/home)