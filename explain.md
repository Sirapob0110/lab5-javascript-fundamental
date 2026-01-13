# Lab 05-3: JavaScript Fundamentals – Explanation

## 1. Variables & Data Types (ตัวแปรและชนิดข้อมูล)

ใน JavaScript ใช้ตัวแปรเพื่อเก็บข้อมูล โดยประกาศได้ 3 แบบหลัก

```js
var x = 10;      // แบบเก่า ไม่แนะนำ
let y = 20;      // ใช้ได้ เปลี่ยนค่าได้
const z = 30;    // ค่าคงที่ เปลี่ยนค่าไม่ได้
```

ชนิดข้อมูลที่พบบ่อย:

* `number` ตัวเลข
* `string` ข้อความ
* `boolean` true / false
* `null` ไม่มีค่า
* `undefined` ยังไม่ถูกกำหนดค่า
* `object` และ `array`

ตัวอย่าง

```js
let name = "JavaScript";
let age = 10;
let isFun = true;
```

---

## 2. Functions (ฟังก์ชัน)

ฟังก์ชันคือชุดคำสั่งที่เรียกใช้ซ้ำได้

### 2.1 Function แบบปกติ

```js
function add(a, b) {
  return a + b;
}
```

### 2.2 Arrow Function

```js
const add = (a, b) => a + b;
```

ข้อดีของ Arrow Function:

* เขียนสั้น
* อ่านง่าย
* ใช้บ่อยใน JavaScript สมัยใหม่

---

## 3. Control Flow (เงื่อนไขการทำงาน)

### if / else

```js
let score = 75;

if (score >= 80) {
  console.log("Grade A");
} else if (score >= 70) {
  console.log("Grade B");
} else {
  console.log("Fail");
}
```

### switch

```js
let day = 1;

switch (day) {
  case 1:
    console.log("Monday");
    break;
  case 2:
    console.log("Tuesday");
    break;
  default:
    console.log("Unknown day");
}
```

---

## 4. Loops (การวนลูป)

### for loop

```js
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

### while loop

```js
let i = 1;
while (i <= 5) {
  console.log(i);
  i++;
}
```

---

## 5. Arrays (อาเรย์)

อาเรย์ใช้เก็บข้อมูลหลายค่า

```js
let fruits = ["apple", "banana", "orange"];
```

การเข้าถึงข้อมูล

```js
console.log(fruits[0]); // apple
```

### Methods ที่ใช้บ่อย

```js
fruits.push("mango");   // เพิ่มท้าย
fruits.pop();           // ลบท้าย
fruits.length;          // จำนวนสมาชิก
```

---

## 6. Array Methods (map, filter, forEach)

```js
let numbers = [1, 2, 3, 4, 5];

numbers.forEach(n => console.log(n));

let double = numbers.map(n => n * 2);

let even = numbers.filter(n => n % 2 === 0);
```

* `forEach` : วนลูปเพื่อทำบางอย่าง
* `map` : แปลงข้อมูล
* `filter` : คัดกรองข้อมูล

---

## 7. สรุป

Lab นี้ช่วยให้เข้าใจพื้นฐาน JavaScript ซึ่งเป็นหัวใจของ Front-end Development โดยเน้น:

* การใช้ตัวแปรและฟังก์ชัน
* การควบคุมเงื่อนไขและลูป
* การใช้งานอาเรย์และเมธอดสำคัญ

ความรู้เหล่านี้สามารถนำไปต่อยอดในการเขียนเว็บแอปพลิเคชันด้วย JavaScript และ Framework ต่าง ๆ ได้

---

จัดทำเพื่อใช้ประกอบการเรียนรายวิชา 88726065 Front-end Web Development
