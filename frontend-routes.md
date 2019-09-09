# Frontend Routes

+ `'/'`
  + `root`
+ `/signin`
  + `SessionForm`
+ `/signup`
  + `SessionForm`

---

+ `/users/:userId`
  + `UserShow`

---

+ `/biz`
  + `SearchForm`
+ `/biz/:id`
  + `BizShow`
+ `/biz-pics/:id`
  + `BizPicsIndex`

---

+ `/map`
  + `RedirectToRoot`
+ `/map/:bizName-:id`
  + `MapShow`