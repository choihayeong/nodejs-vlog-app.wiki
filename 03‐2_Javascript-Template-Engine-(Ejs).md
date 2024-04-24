# 03‐2_Javascript Template Engine (Ejs)

## Setting

- Using static html with ejs [Ejs](https://ejs.co/)

- [rendering static html instead of dynamic template](https://stackoverflow.com/questions/4529586/render-basic-html-view)

- server.js에 다음과 같이 입력

```javascript
// server.js

app.set("views", __dirname + "/views");
app.engine("html", require("ejs").renderFile);

```

- 다음과 같이 html 렌더링

```javascript
// controller.js

export const trending = (req, res) => res.render("main.html", {pageTitle: "Main", fakeUser});

```

## Conditional

```html
<p>
    <% if (fakeUser.loggedIn) { %>
        <h2>Hello <%= fakeUser.name %></h2>
    <% } else { %>
        <h2>Hello Stranger</h2>
    <% } %>
</p>
```

## Iteration

```html
<ul>
    <% for (let i = 0; i < menus.length; i++) { %>
        <li>
            <%= menus[i] %>
        </li>
    <% } %>
</ul>
```

```html
<ul>
    <% menus.forEach(menu => {%>
        <li><%= menu %></li>
    <% }) %>
</ul>
```

