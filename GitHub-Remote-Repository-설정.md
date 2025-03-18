### 🚩 새로운 Repository 주소

https://github.com/encore-SKN11/ML-3Team

### 1️⃣ git remote -v

![스크린샷 2025-03-18 091044](https://github.com/user-attachments/assets/51343f33-b616-4c25-bdb5-e21b73042f90)

- 확인해야 할 것
    - git branch
        - 저는 hyg 브랜치에 있는 것을 알 수 있는데 만약 터미널 설정을 안 하셔서 바로 볼 수 없으시면 `git branch` 명령어를 입력해 주세요!
    - git remote -v
        - 어떤 원격 레포지토리에 연결되어 있는지 확인해 주셔야 하는데 모두 사진과 같은 원격 레포지토리에 연결되어 있을 겁니다

<br/><br/>

### 2️⃣ git switch main & git pull origin main

- `git switch main`
    - 우선 브랜치를 main으로 변경해주고
- `git pull origin main`
    - 원격 레포지토리의 main 브랜치에 있는 코드를 당겨와줄게요!

![스크린샷 2025-03-18 093128](https://github.com/user-attachments/assets/2fd83041-ac41-4a15-a3b3-5fb1d3a6d7a1)

- 사진처럼 이런게 뜰텐데 만약 merge 어쩌구로 시작하는 화면이라면 esc + shift + p 하고 enter를 쳐주면 사진처럼 이렇게 나올 겁니다

<br/><br/>

### 3️⃣ git remote remove origin

- 현재 연결되어 있는 원격 레포지토리를 제거하는 명령어
- origin이라는 것은 현재 연결되어 있는 원격 레포지토리의 별칭이라고 생각해 주시면 됩니다~
- 이 명령어를 입력하시고 다시 `git remote -v`를 하시면 아무것도 안 뜨고, 원격 레포지토리가 성공적으로 제거된 것 입니다!

![스크린샷 2025-03-18 093256](https://github.com/user-attachments/assets/2a77ebed-c3bd-47bf-8257-b3ebdbf8c6f3)

<br/><br/>

### 4️⃣ git remote add origin

- 이제 새로운 레포지토리를 연결해 줄게요!

```bash
git remote add origin https://github.com/encore-SKN11/ML-3Team.git
```

- 명령어를 입력하고 이번에도 git remote -v를 입력하면 방금 연결한 url이 뜹니다

![스크린샷 2025-03-18 093332](https://github.com/user-attachments/assets/bcba3aa6-5f01-486c-a6c5-56e186735d25)

<br/><br/>

### 5️⃣ git pull origin main

- git pull 을 한 번 더 해서 코드를 당겨와줍니다
- 저는 이미 pull 받아와서 사진처럼 이미 업데이트되었다고 뜹니다~

![image](https://github.com/user-attachments/assets/ef401c45-b87f-4cc4-849a-528d9512f681)

<br/><br/>

### 6️⃣ git switch <이니셜>

- 이제 본인의 브랜치에서 코드를 작성해주시면 됩니다!