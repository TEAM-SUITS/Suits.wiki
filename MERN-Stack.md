# MERN Stack
## MERN Stack이란?
- MongoDB + Express + React + Node.js

- **MongoDB** : 문서지향적 오픈소스 데이터베이스

  - 문서지향적 → 모든 데이터가 key-value로 이루어진 JSON 객체 형태의 문서로 저장됨.

  - 특징

    1. NoSQL

    2. Schema-free

    3. 비 관계형 데이터 베이스

  - cf.) RDBMS(Relation Database Management System) : RDB(관계형 데이터베이스)를 생성, 수정 및 관리할 수 있는 소프트웨어로, 모든 데이터를 2차원의 테이블(기본 데이터 저장 단위)로 표현함.

  ![database concepts](https://github.com/ahnanne/react-fastcampus/blob/b3caeeeb5df5f655336bf9b98ec5be811fe22384/assets/mongo1.png?raw=true)

- **Express** : Node.js를 위한 웹 프레임워크

  - Node.js로 서버를 쉽게 구성할 수 있도록 하는 프레임워크

- **React** : 자바스크립트 프론트엔드 프레임워크

- **Node.js** : 자바스크립트를 브라우저가 아닌 환경에서도 사용할 수 있도록 하는, V8 기반의 자바스크립트 런타임

- **Mongoose** : Node.js와 MongoDB를 위한 ODM(Object Data Mapping) library

  - Mongoose의 장점 : **스키마(Schema)** → 몽구스는 사용자가 작성한 스키마를 기준으로, 데이터를 DB에 넣기 전에 검사를 먼저 하게 됨. 스키마에 어긋나는 데이터가 있을 경우 에러를 발생시킴. (SQL의 테이블과 비슷한 역할!)

  - 스키마를 설정할 때 인덱스를 걸어둘 수도 있으며 기본값도 설정해줄 수 있음.

  - 보통 하나의 파일에 하나의 스키마를 작성함.

___
## 참고
- [YouTube freeCodeCamp.org, "Learn the MERN Stack - Full Tutorial (MongoDB, Express, React, Node.js)"](https://youtu.be/7CqJlxBYj-M)
- [코딩스타트, "DB - MongoDB란?(NoSQL,Document)"](https://coding-start.tistory.com/273)
- [개발자를 꿈꾸는 프로그래머, "RDB, RDBMS 란?"](https://jwprogramming.tistory.com/52)
- [Suwoni블로그, "05. MongoDB(몽고디비) Study - 데이터 읽기 (find)"](https://cionman.tistory.com/48)
- [velog madpotato1713, "[JAVASCRIPT] express란?"](https://velog.io/@madpotato1713/JAVASCRIPT-express%EB%9E%80)
- [Poiemaweb, "Node.js(express)와 MongoDB 연동 RESTful API - Mongoose"](https://poiemaweb.com/mongoose)
- [ZeroCho Blog, "(MongoDB) Mongoose(몽구스) 스키마(Schema)"](https://www.zerocho.com/category/MongoDB/post/59a1870210b942001853e250)