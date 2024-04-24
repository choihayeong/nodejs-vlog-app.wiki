# 03-1_Javascript Template Engine (Pug)

express로 쓰는 템플릿 엔진으로는 ejs, pug 등이 있음

## Setting

- pug 설치

```bash
npm i pug
```

- `server.js`에 다음을 추가 [express 공식문서](https://expressjs.com/en/5x/api.html#app.set)

```javascript
// ...
const app = express();
const logger = morgan("dev");

// 아래 두 줄 부분 추가
app.set("view engine", "pug");
app.set("views", process.cwd() + "/src/views");
```

- src 폴더에 하위 폴더로 views 폴더 추가 후 `home.pug` 파일 생성

```pug
doctype html
html(lang="ko")
  head
    meta(charset="UTF-8")
    meta(name="viewport", content="width=device-width, initial-scale=1.0")
    title vlog app
  body
    h1 Welcome Stranger :P
    footer &copy; 2024 VlogApp
```

- home이 보이고자 하는 컨트롤러에 다음과 같이 렌더링

```javascript
// videoController.js

export const trending = (req, res) => res.render("home");
```

## Extending Templates : Inheritance

- `views/base.pug` 파일 생성

  - 반복되는 레이아웃을 형성하는 `base.pug` 파일을 다음과 같이 작성한다. 바꿔야 되는 부분은 `block content` 부분을 이용함.

  - [pug 공식문서](https://pugjs.org/language/inheritance.html)

```pug
//- base.pug
doctype html
html(lang="ko")
  head
    meta(charset="UTF-8")
    meta(name="viewport", content="width=device-width, initial-scale=1.0")
    block title
  body
    block content
  include partials/footer.pug
```

```pug
//- home.pug
extends base.pug

block title
  title Home | easy-vlog

block content
  h1 Home!
```

```pug
//- watch.pug
extends base.pug

block title
  title Watch | easy-vlog

block content
  h1 Watch This Video
```

## Variables to Templates

- pug 파일 내에 `#{variable}` 모양으로 변수를 만들수 있음

```pug
doctype html
html(lang="ko")
  head
    meta(charset="UTF-8")
    meta(name="viewport", content="width=device-width, initial-scale=1.0")
    title #{pageTitle} | Easy-Vlog
  body
    block content
  include partials/footer.pug
```

- `controller.js` 파일에서 해당 변수의 값을 보낼 수 있다.

```javascript
export const trending = (req, res) => res.render("home", { pageTitle: "Home" });

export const getVideo = (req, res) => {
  const { id } = req.params;

  return res.render("watch", { serialNumber: id });
};
```

## Styles 적용 : MVP.css

- `base.pug`파일에 다음과 같이 임포트

```pug
//- base.pug
head
  //- ...
  link(rel="stylesheet", href="https://unpkg.com/mvp.css")
```

- 변수를 다음과 같이도 할당할 수 있음 (`h1=pageTitle`)

```pug
//- base.pug
body
  header
    h1=pageTitle
```

## Conditional

- [pug : conditional](https://pugjs.org/language/conditionals.html)

```javascript
// videoController.js
const fakeUser = {
  name: "Brooksy Eiffel",
  loggedIn: false,
};

export const trending = (req, res) =>
  res.render("home", { pageTitle: "Home", fakeUser });
```

```pug
//- base.pug
header
  if fakeUser.loggedIn
    small Hello #{fakeUser.userName}
  else
    small Hello Stranger
  nav
    ul
      if fakeUser.loggedIn
        li
          a(href="/logout") Log out
      else
        li
          a(href="/login") Login
```

## Iteration

- [pug : Iteration](https://pugjs.org/language/iteration.html)

- Basic Usage

```javascript
// videoController.js
export const trending = (req, res) => {
  const videos = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

  return res.render("home", { pageTitle: "Home", videos });
};
```

```pug
//- home.pug
extends base

block content
  h2  Welcome here you can see trending videos
  ul
    each video in videos
      li=video
    else
      li Sorry, nothing found.
```

- Object Array

```javascript
// videoController.js
export const trending = (req, res) => {
  const videos = [
    {
      title: "Welcome :)",
      rating: 4,
      comments: 2,
      createdAt: "2 Minutes Ago",
      views: "1000",
      idx: 1,
    },
    {
      title: "#2 Video",
      rating: 4,
      comments: 2,
      createdAt: "2 Minutes Ago",
      views: "1000",
      idx: 2,
    },
    {
      title: "Whatups",
      rating: 4,
      comments: 2,
      createdAt: "2 Minutes Ago",
      views: "1000",
      idx: 3,
    },
  ];

  return res.render("home", { pageTitle: "Home", videos });
};
```

```pug
//- home.pug
extends base

block content
  h2  Welcome here you can see trending videos
  each video in videos
    div
      h4=video.title
      ul
        li #{video.rating} / 5
        li #{video.comments} comments.
        li Posted #{video.createdAt}.
        li #{video.views} views.
  else
    div Sorry, nothing found.
```

## Mixin

- [pug : mixins](https://pugjs.org/language/mixins.html)

- `src/views/` 하위 폴더 `mixins`를 만든다. 해당 폴더 안에 `video.pug` 파일을 추가

```pug
//- src/views/mixins/video.pug
mixin video(info)
  div
    h4=info.title
    ul
      li #{info.rating} / 5
      li #{info.comments} comments.
      li Posted #{info.createdAt}.
      li #{info.views} views.
```

- `home.pug` 파일에 다음과 같이 작성

```pug
//- src/views/home.pug
extends base
include mixins/video

block content
  h2 Welcome here you can see trending videos
  each item in videos
    +video(item)
  else
    div Sorry, nothing found.
```

### 참고링크 🔗

- [pug 공식문서](https://pugjs.org/api/getting-started.html)
- [MVP.css](https://andybrewer.github.io/mvp/)
