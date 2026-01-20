# ⭐️ General added features


- Dockerization of both repositories: [ghcertified](https://github.com/FidelusAleksander/ghcertified) and [quizdown-js](https://github.com/bonartm/quizdown-js)
- Bookmark button to save questions that can be answered before ending the quiz.

## 0.6.1

- ***Add flag bookmark***
    
    - [x] Add bookmark icon (toggle between regular and filled).

    - [x] Add bookmark translations.
    
    - [x] Add logic to save questions that can be answered later.
    
- ***Add finishing practice test early***

     - [ ] Add stop icon to finish early.

    - [ ] Add confirmation modal when the user finishes the test early
      - [ ] Show number of answered questions
      - [ ] Show number of unanswered questions
      - [ ] Add "Finish anyway" confirmation button

---
## 0.6.0

- Add docker to ghcertified and quizdown.
    
    
    ✅ Ghcertified deployment with docker.
    
    ✅ Quizdown-js deployment with docker.
    
    **Structure**
    
    ```jsx### ## # 
    root
     |
     |———ghcertified
     |       |--Dockerfile
     |			 |--docker-compose.yml
     |
     |———quizdownJS
    	       |--Dockerfile
    			   |--docker-compose.yml  
    ```