# shop69

프레임워크 없이 PHP와 MySQL로 만든 쇼핑몰입니다. 회원가입부터 주문, 관리자 화면까지 쇼핑몰의 기본 흐름을 처음부터 끝까지 직접 짰습니다.

![shop69 메인 화면](https://github.com/user-attachments/assets/6dc48c1d-a3bf-46c3-9171-830a049d412a)

## Overview

학과 PHP 수업에서 웹이 요청을 받아 DB를 읽고 화면을 만드는 과정을 직접 다뤄 보려고 만든 프로젝트입니다. 같은 학기 학과 쇼핑몰 경진대회에 출품해 은상을 받았습니다.

| | |
| --- | --- |
| 기간 | 2025 1학기 |
| 팀 | 개인 |
| 결과 | 2025 온라인쇼핑몰 개발 경진대회 은상, 사용자 화면과 관리자 화면 |

## Features

- **회원**: 가입, 아이디 중복 확인, 로그인, 아이디·비밀번호 찾기, 정보 수정. 주소 입력은 도로명주소 검색으로 돕습니다.
- **상품**: 메인 진열, 카테고리, 검색, 상세 보기, 옵션 선택. 최근 본 상품은 쿠키로 보여줍니다.
- **장바구니와 주문**: 담기, 수량 변경, 삭제, 주문서 작성, 주문 내역 조회.
- **게시판**: FAQ, 상품 문의와 답글.
- **관리자 (`/admin`)**: 상품(이미지 업로드 포함), 옵션, 주문 상태, 회원, FAQ 관리.

## Tech Stack

| 영역 | 사용 기술 |
| --- | --- |
| Backend | PHP (절차형, 프레임워크 없음), MySQL, 세션 로그인 |
| Frontend | HTML, CSS, JavaScript, Bootstrap 5, jQuery |

## Getting Started

PHP와 MySQL이 있는 환경(XAMPP 등)에서 레포를 웹 루트에 두고, `common.php`의 DB 접속 정보를 자기 환경에 맞게 바꿉니다. 회원 예시 데이터는 `member_data.csv`에 있습니다(가상의 데이터).

## Structure

```
├── main.php, main_top.php     # 메인과 공통 머리글
├── member_*.php               # 회원
├── product*.php               # 상품
├── cart*.php                  # 장바구니
├── order*.php, jumun*.php     # 주문, 주문 조회
├── qa*.php, faq*.php          # 문의, FAQ
├── juso/                      # 주소 검색
├── common.php                 # DB 연결, 공통 함수
└── admin/                     # 관리자 화면
```

## Limitations

수업 과제로 만든 코드라 실제 서비스에 그대로 쓰면 안 되는 부분이 있습니다.

- 비밀번호를 해시하지 않고 저장합니다.
- SQL을 문자열로 이어 붙여 실행합니다(prepared statement 없음).

같은 쇼핑몰 도메인을 이후 Next.js + Supabase로 다시 만들면서 이 문제들을 DB 쪽에서 막은 작업이 [CHECKMATE](https://github.com/SkyWith628/checkmate)입니다.
