<!-- Question 1 -->
What is JS, क्यों use होता है
1. JavaScript क्या है?

JavaScript (JS) एक High-level, Lightweight, Interpreted, Programming Language है।

इसे Netscape ने 1995 में बनाया था (पहला नाम LiveScript था)।

ये Web Development की core language है और HTML + CSS के साथ मिलकर काम करती है।

आज JavaScript सिर्फ websites के लिए ही नहीं, बल्कि Mobile Apps, Desktop Apps, Backend Development (Node.js), Game Development आदि में भी use होती है।

👉 यानी JavaScript = Browser की language + Universal Programming Language

2. JavaScript का Use कहाँ होता है?

✅ Frontend Development → Websites को interactive और dynamic बनाना
✅ Backend Development → Node.js से server-side programming
✅ Mobile Apps → React Native, Ionic, NativeScript
✅ Desktop Apps → Electron.js (VS Code भी इसी से बना है)
✅ Game Development → Phaser.js, Babylon.js
✅ Machine Learning / AI → TensorFlow.js

3. JavaScript Features

Interpreted: Code को directly browser run करता है, compile करने की ज़रूरत नहीं।

Cross-platform: हर OS और Browser पर चलता है।

Event-driven: User interaction पर तुरंत response देता है।

Object-oriented (prototype based)

Asynchronous: API calls, timers, etc. को बिना रुकावट handle करता है।

Dynamic typing: Variable का type runtime पर decide होता है।

<!-- Question -2 -->
Variables (var, let, const)
1. Variable क्या है?

Variable एक container (डिब्बा) है जिसमें हम data store करते हैं।
जैसे हम mathematics में x = 10 लिखते हैं, वैसे ही JS में variable बनाते हैं।

<!-- Types of Variables in JavaScript -->
<!-- 🟢 (A) var -->

Old keyword (ES5 तक बहुत use होता था)

Function-scoped होता है (block-scoped नहीं)।

Re-declare और Re-assign दोनों कर सकते हो।

Hoisting support करता है।

<!-- (B) let -->

ES6 (2015) में introduce हुआ।

Block-scoped होता है (curly braces {} के अंदर तक limited)।

Re-declare ❌ नहीं कर सकते (same scope में)।

Re-assign ✅ कर सकते हो।

ये भी hoist होते हैं लेकिन Temporal Dead Zone (TDZ) में रहते हैं।

मतलब जब तक इनको declare नहीं करोगे, access नहीं कर सकते।

<!-- (C) const -->

Constant variable (fixed value)।

Block-scoped होता है।

Re-declare ❌ नहीं कर सकते।

Re-assign ❌ नहीं कर सकते।

ये भी hoist होते हैं लेकिन Temporal Dead Zone (TDZ) में रहते हैं।

मतलब जब तक इनको declare नहीं करोगे, access नहीं कर सकते।


<!-- Hoisting क्या है? -->

👉 Hoisting एक JavaScript mechanism है जिसमें variables और functions को code execution से पहले memory में allocate कर दिया जाता है।

<!-- Hoisting का Use -->
1. JavaScript का Execution Model

JavaScript एक interpreted language है, और execution शुरू करने से पहले वो पूरे code को scan करता है →
इस दौरान:

Variables & Functions memory में store हो जाते हैं।

Execution बाद में line by line होता है।

👉 इसी process को हम Hoisting कहते हैं।

| Keyword      | Hoisting Behavior                                          |
| ------------ | ---------------------------------------------------------- |
| **var**      | Hoisted → value `undefined` मिलती है                       |
| **let**      | Hoisted → लेकिन TDZ में रहता है (declare से पहले access ❌) |
| **const**    | Hoisted → लेकिन TDZ में रहता है (declare से पहले access ❌) |
| **function** | Hoisted पूरी तरह (declare से पहले use कर सकते हो)          |

console.log(x); // undefined
var x = 5;

console.log(y); // ❌ ReferenceError
let y = 10;

sayHello(); // ✅ "Hello JS"
function sayHello() {
  console.log("Hello JS");
}

<!-- Question 3 -->
Data Types (String, Number, Boolean, Null, Undefined, BigInt, Symbol)
JS में data types दो categories में आते हैं:

1-Primitive Data Types 2 Non Primitive Data Type (object , array, function)

(A) String

👉 Text (words, characters) represent करने के लिए।

Single quotes ' ', double quotes " ", या backticks ` ` (template literals)।
✅ (B) Number

👉 Integer और decimal दोनों को represent करता है।
✅ (C) Boolean

👉 सिर्फ दो values: true या false
Mostly conditions में use होता है।
✅ (D) Null

👉 Intentional empty value (जानबूझकर खाली छोड़ा गया)।
✅ (E) Undefined

👉 जब variable declare किया गया है लेकिन value assign नहीं हुई।
✅ (F) BigInt

👉 बहुत बड़े integers (जो normal Number से बड़े हों) store करने के लिए।
n suffix use होता है।

let big = 123456789012345678901234567890n;
console.log(big); // 123456789012345678901234567890n
✅ (G) Symbol

👉 Unique और immutable identifier बनाने के लिए।

let id1 = Symbol("id");
let id2 = Symbol("id");

console.log(id1 === id2); // false (हर बार unique बनता है)