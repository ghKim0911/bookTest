# DOM Tree, Component

### DOM Tree

> DOM(Document Object Model)를 Tree(트리구조-자료구조)로 표현한 것

```html
<html>
  <body>
    <h1>안녕하세요</h1>
    <p>이건 문단입니다.</p>
  </body>
</html>
```

```
        Document
           |
         <html>
           |
         <body>
         /     \
     <h1>     <p>
```

### Componet?

> Vue에서의 모듈 개념
>
> HTML+CSS+JS가 하나의 모듈
>
> 보통 .vue로 만들어져 있음

```html
<!-- HelloWorld.vue -->
<template>
  <h1>안녕하세요, {{ name }}!</h1>
</template>

<script>
export default {
  props: ['name']
}
</script>

<style scoped>
h1 { color: teal; }
</style>
```

vue3에서의 DOM Tree는 root(최상단) 하위와 그 다음 컴포넌트 단위로 내려감 (컴포넌트도 자신만의 DOM 구조를 가지고 있기 때문)

