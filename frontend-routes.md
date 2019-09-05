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
+ `/biz/:bizName-:id`
  + `BizShow`
+ `/biz-pics/:bizName-:id`
  + `BizPicsIndex`
+ `/biz-pics/:bizName-:id/:picId`
  + `BizPicShow`

---

+ `/map`
  + `RedirectToRoot`
+ `/map/:bizName-:id`
  + `MapShow`