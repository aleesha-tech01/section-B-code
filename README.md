# SECTION-B:
## B1 (code)

```
// ============================================
// B1: Predict Output + Fix Hoisting Bugs
// ============================================

// ========== PREDICTIONS & EXPLANATIONS ==========

/*
console.log(a); // undefined
console.log(b); // ReferenceError
console.log(c); // ReferenceError

var a = 10;
let b = 20;
const c = 30;

Explanation:
- var is hoisted and initialized with undefined.
- let and const are hoisted but remain in TDZ.
*/

/*
var a = 99; // Allowed
let b = 88; // SyntaxError
const c = 77; // SyntaxError

Explanation:
- var can be re-declared.
- let and const cannot be re-declared in the same scope.
*/

/*
const user = { name: "Asad" };

user.name = "Ali"; // Allowed
user = {}; // TypeError

Explanation:
- const allows property modification.
- const does not allow reassignment.
*/


// ============================================
// FIXED VERSION (RUNNABLE)
// ============================================

console.log("===== FIXED VERSION =====");

// Variables declared before use
var a = 10;
let b = 20;
const c = 30;

console.log("a =", a);
console.log("b =", b);
console.log("c =", c);

// var re-declaration is allowed
var a = 99;

console.log("\nAfter var re-declaration:");
console.log("a =", a);

// let and const cannot be re-declared
// let b = 88;
// const c = 77;


// const object behavior
const user = {
  name: "Asad"
};

console.log("\nOriginal user:");
console.log(user);

// Property modification is allowed
user.name = "Ali";

console.log("\nAfter property change:");
console.log(user);

// Reassignment is NOT allowed
// user = {};

console.log(
  "\nuser = {} would throw: TypeError: Assignment to constant variable"
);

// Create a new object using a new variable
const newUser = {};

console.log("\nnewUser:");
console.log(newUser);

```
## OUTPUT:

<img width="795" height="801" alt="Screenshot 2026-06-14 124641" src="https://github.com/user-attachments/assets/9e63c3d5-4b1d-498b-9e9d-dbbaa4aa1435" />


# B2:
## code:

```
// ============================================
// B2: typeAnalyser Function
// ============================================

function typeAnalyser(value) {
    const result = {
        input: value,
        typeofResult: typeof value,
        isNull: value === null,
        isArray: Array.isArray(value),
        toNumber: Number(value),
        toBoolean: Boolean(value),
        toString: String(value)
    };
    return result;
}

// ========== TEST CALLS WITH ALL REQUIRED VALUES ==========

console.log("=== typeAnalyser(42) ===");
console.log(typeAnalyser(42));
// Expected: { input: 42, typeofResult: 'number', isNull: false, isArray: false,
//             toNumber: 42, toBoolean: true, toString: '42' }

console.log("\n=== typeAnalyser('hello') ===");
console.log(typeAnalyser('hello'));
// Expected: { input: 'hello', typeofResult: 'string', isNull: false, isArray: false,
//             toNumber: NaN, toBoolean: true, toString: 'hello' }

console.log("\n=== typeAnalyser(null) ===");
console.log(typeAnalyser(null));
// Expected: { input: null, typeofResult: 'object', isNull: true, isArray: false,
//             toNumber: 0, toBoolean: false, toString: 'null' }
// NOTE: typeof null === 'object' is a famous bug from 1995, never fixed for backward compatibility

console.log("\n=== typeAnalyser([]) ===");
console.log(typeAnalyser([]));
// Expected: { input: [], typeofResult: 'object', isNull: false, isArray: true,
//             toNumber: 0, toBoolean: true, toString: '' }
// NOTE: Boolean([]) is TRUE! Empty array is truthy!

console.log("\n=== typeAnalyser(undefined) ===");
console.log(typeAnalyser(undefined));
// Expected: { input: undefined, typeofResult: 'undefined', isNull: false, isArray: false,
//             toNumber: NaN, toBoolean: false, toString: 'undefined' }

console.log("\n=== typeAnalyser(true) ===");
console.log(typeAnalyser(true));
// Expected: { input: true, typeofResult: 'boolean', isNull: false, isArray: false,
//             toNumber: 1, toBoolean: true, toString: 'true' }

console.log("\n=== typeAnalyser(0) ===");
console.log(typeAnalyser(0));
// Expected: { input: 0, typeofResult: 'number', isNull: false, isArray: false,
//             toNumber: 0, toBoolean: false, toString: '0' }
// NOTE: Boolean(0) is FALSE! 0 is falsy!

console.log("\n=== typeAnalyser('') ===");
console.log(typeAnalyser(''));
// Expected: { input: '', typeofResult: 'string', isNull: false, isArray: false,
//             toNumber: 0, toBoolean: false, toString: '' }
// NOTE: Boolean('') is FALSE! Empty string is falsy!
```
## OUtPUT:
<img width="411" height="644" alt="Screenshot 2026-06-14 125442" src="https://github.com/user-attachments/assets/cf0f1bdf-81a5-488a-9e10-c4010e2ca8b0" />

<img width="360" height="603" alt="Screenshot 2026-06-14 125557" src="https://github.com/user-attachments/assets/76602b42-278f-4bae-b939-d0dc2abda316" />

<img width="484" height="636" alt="Screenshot 2026-06-14 125638" src="https://github.com/user-attachments/assets/1b5a8fa0-c14f-40ab-94d5-504581813b9b" />

<img width="598" height="717" alt="Screenshot 2026-06-14 125724" src="https://github.com/user-attachments/assets/b832cf73-ffcd-468c-bdd4-1936ab227bed" />

# B3:
## code:
```
// ============================================
// B3: calculateDiscount Function
// ============================================

function calculateDiscount(price, userType, isMember) {
    // Rule 1: Guard clause - validate price first
    if (typeof price !== 'number' || isNaN(price) || price <= 0) {
        return 'Invalid price';
    }

    let finalPrice = price;

    // Rule 2: Admin users get 50% off
    if (userType === 'admin') {
        finalPrice = finalPrice * 0.5;
    }
    // Rule 3: Price > 1000 gets 20% off
    else if (price > 1000) {
        finalPrice = finalPrice * 0.8;
    }
    // Rule 4: Price > 500 gets 10% off
    else if (price > 500) {
        finalPrice = finalPrice * 0.9;
    }

    // Rule 5: Members get additional 5% off (applied AFTER above discounts)
    if (isMember === true) {
        finalPrice = finalPrice * 0.95;
    }

    // Rule 6: Final price must not go below 1 (minimum price)
    if (finalPrice < 1) {
        finalPrice = 1;
    }

    // Rule 7: Return rounded to 2 decimal places
    return parseFloat(finalPrice.toFixed(2));
}

// ========== REQUIRED TEST CASES ==========

console.log("=== Test 1: calculateDiscount(1200, 'user', false) ===");
console.log(calculateDiscount(1200, 'user', false));
// Expected: 960.00
// Explanation: 1200 > 1000, so 20% off → 1200 * 0.8 = 960
// Not admin, not member → no extra discounts

console.log("\n=== Test 2: calculateDiscount(1200, 'user', true) ===");
console.log(calculateDiscount(1200, 'user', true));
// Expected: 912.00
// Explanation: 1200 > 1000, 20% off → 960
// Member gets additional 5% → 960 * 0.95 = 912

console.log("\n=== Test 3: calculateDiscount(600, 'admin', true) ===");
console.log(calculateDiscount(600, 'admin', true));
// Expected: 285.00
// Explanation: Admin gets 50% off → 600 * 0.5 = 300
// Member gets additional 5% → 300 * 0.95 = 285

console.log("\n=== Test 4: calculateDiscount(-50, 'user', false) ===");
console.log(calculateDiscount(-50, 'user', false));
// Expected: 'Invalid price'
// Explanation: price <= 0, fails guard clause

console.log("\n=== Test 5: calculateDiscount('abc', 'user', false) ===");
console.log(calculateDiscount('abc', 'user', false));
// Expected: 'Invalid price'
// Explanation: typeof 'abc' !== 'number', fails guard clause

// ========== ADDITIONAL EDGE CASE TESTS ==========
console.log("\n=== Bonus Tests ===");

console.log("\nPrice = 500 (not > 500, no discount):");
console.log(calculateDiscount(500, 'user', false)); // 500.00

console.log("\nPrice = 501 (just over 500, 10% off):");
console.log(calculateDiscount(501, 'user', false)); // 450.90

console.log("\nAdmin + very low price:");
console.log(calculateDiscount(1, 'admin', false)); // 0.5 → but minimum is 1, so 1.00

console.log("\nMember only (no other discounts):");
console.log(calculateDiscount(100, 'user', true)); // 100 * 0.95 = 95.00
```
## OUTPUT:

<img width="659" height="814" alt="Screenshot 2026-06-14 122528" src="https://github.com/user-attachments/assets/6046dd9b-70ba-43d8-963a-931a623dbf15" />

# B4:
## code:
```
// ============================================
// B4: Find & Fix Pass-by-Reference / Shallow Copy Bugs
// ============================================

// ========== BUG 1: Cart Duplication Bug ==========
console.log("=== BUG 1: Cart Duplication ===");

// Original buggy code (commented):
/*
const cart1 = { items: ['JS Book', 'React Book'], total: 150 };
const cart2 = { ...cart1 };          // Shallow copy - items array is still shared!
cart2.items.push('Node Book');       // This MUTATES cart1.items too!
console.log(cart1.items);            // ['JS Book', 'React Book', 'Node Book'] ← BUG!
*/

// Explanation of the bug:
// { ...cart1 } creates a SHALLOW copy. The outer object is new, but the 'items' array
// inside is still the SAME reference. So cart2.items.push() modifies the shared array.

// FIXED VERSION:
const cart1 = { items: ['JS Book', 'React Book'], total: 150 };
const cart2 = structuredClone(cart1);   // Deep copy - completely independent!
cart2.items.push('Node Book');

console.log("cart1.items:", cart1.items);  // ['JS Book', 'React Book'] ← FIXED!
console.log("cart2.items:", cart2.items);  // ['JS Book', 'React Book', 'Node Book']

// Alternative fix using spread for nested arrays:
const cart1Alt = { items: ['JS Book', 'React Book'], total: 150 };
const cart2Alt = { ...cart1Alt, items: [...cart1Alt.items] }; // Spread items too
cart2Alt.items.push('Node Book');
console.log("\nAlternative fix - cart1Alt.items:", cart1Alt.items); // Unchanged!


// ========== BUG 2: Function Mutating Original ==========
console.log("\n=== BUG 2: Function Mutating Original ===");

// Original buggy code (commented):
/*
function applyTax(order) {
    order.total = order.total * 1.17;    // MUTATES the original order!
    return order;
}
const myOrder = { id: 1, total: 100 };
const taxedOrder = applyTax(myOrder);
console.log(myOrder.total);               // 117 ← BUG! Original was mutated!
*/

// Explanation of the bug:
// Objects are passed by reference (reference passed by value). When we modify
// order.total inside the function, we're modifying the SAME object that myOrder points to.

// FIXED VERSION:
function applyTax(order) {
    // Return a NEW object, don't mutate the original
    return { ...order, total: order.total * 1.17 };
}

const myOrder = { id: 1, total: 100 };
const taxedOrder = applyTax(myOrder);

console.log("myOrder.total:", myOrder.total);       // 100 ← FIXED! Original unchanged
console.log("taxedOrder.total:", taxedOrder.total); // 117 ← New object with tax


// ========== BUG 3: Config Reset That Doesn't Work ==========
console.log("\n=== BUG 3: Config Reset Bug ===");

// Original buggy code (commented):
/*
const defaultConfig = { theme: 'dark', lang: 'en', nested: { fontSize: 14 } };
function resetConfig(config) {
    config = { ...defaultConfig };        // Reassigning param does NOT affect original!
    config.nested.fontSize = 14;          // But this mutates the shared nested object
}
const appConfig = { theme: 'light', lang: 'ur', nested: { fontSize: 20 } };
resetConfig(appConfig);
console.log(appConfig.theme);             // 'light' ← param reassignment didn't work
console.log(appConfig.nested.fontSize);   // 14 ← but nested was mutated!
*/

// Explanation of the bug:
// 1. Reassigning 'config' inside the function only changes the local variable,
//    it does NOT affect the original appConfig outside.
// 2. config.nested.fontSize = 14 mutates the shared nested object because
//    { ...defaultConfig } only does a SHALLOW copy - nested objects are shared.

// FIXED VERSION:
const defaultConfig = { theme: 'dark', lang: 'en', nested: { fontSize: 14 } };

function resetConfig(config) {
    // Return a deep clone instead of trying to reassign the parameter
    return structuredClone(defaultConfig);
}

const appConfig = { theme: 'light', lang: 'ur', nested: { fontSize: 20 } };
const resetAppConfig = resetConfig(appConfig);

console.log("appConfig.theme:", appConfig.theme);                 // 'light' ← Original unchanged
console.log("appConfig.nested.fontSize:", appConfig.nested.fontSize); // 20 ← Original unchanged
console.log("resetAppConfig.theme:", resetAppConfig.theme);             // 'dark' ← New reset config
console.log("resetAppConfig.nested.fontSize:", resetAppConfig.nested.fontSize); // 14

// Alternative: If you want to modify the original, you must mutate it directly
function resetConfigInPlace(config) {
    config.theme = defaultConfig.theme;
    config.lang = defaultConfig.lang;
    config.nested = { ...defaultConfig.nested }; // Or structuredClone for deep
}

const appConfig2 = { theme: 'light', lang: 'ur', nested: { fontSize: 20 } };
resetConfigInPlace(appConfig2);
console.log("\nAfter in-place reset - appConfig2.theme:", appConfig2.theme); // 'dark'
```

## OUTPUT:

<img width="731" height="500" alt="Screenshot 2026-06-14 123306" src="https://github.com/user-attachments/assets/fa35c4f5-58a0-4ba6-aa51-f137f569b777" />

# B4:
## code:
```
// ============================================
// B5: Pure Functions Library (Never Mutate Inputs)
// ============================================

// Pure Function 1: addToCart
// Returns NEW array with item added - original cart unchanged
function addToCart(cart, item) {
    return [...cart, item];  // Spread creates new array, original untouched
}

// Test:
const cart1 = ['milk', 'eggs'];
const newCart1 = addToCart(cart1, 'bread');
console.log("=== addToCart ===");
console.log("newCart1:", newCart1);      // ['milk', 'eggs', 'bread']
console.log("cart1 (original):", cart1);  // ['milk', 'eggs'] ← UNCHANGED!


// Pure Function 2: updateUserAge
// Returns NEW user object with updated age - original unchanged
function updateUserAge(user, newAge) {
    return { ...user, age: newAge };  // Spread creates new object
}

// Test:
const user1 = { name: 'Ali', age: 25 };
const newUser1 = updateUserAge(user1, 26);
console.log("\n=== updateUserAge ===");
console.log("newUser1:", newUser1);      // { name: 'Ali', age: 26 }
console.log("user1 (original):", user1);  // { name: 'Ali', age: 25 } ← UNCHANGED!


// Pure Function 3: incrementScore
// Returns NEW scores object with player's score incremented
function incrementScore(scores, playerName) {
    return { ...scores, [playerName]: (scores[playerName] || 0) + 1 };
    // Uses computed property [playerName] to update specific key
}

// Test:
const scores1 = { Ali: 5, Sara: 3 };
const newScores1 = incrementScore(scores1, 'Ali');
console.log("\n=== incrementScore ===");
console.log("newScores1:", newScores1);      // { Ali: 6, Sara: 3 }
console.log("scores1 (original):", scores1);  // { Ali: 5, Sara: 3 } ← UNCHANGED!


// Pure Function 4: reverseString
// Returns reversed string without modifying original
// NOTE: Strings are ALREADY immutable in JavaScript!
// You cannot modify a string in-place - any 'modification' creates a new string.
function reverseString(str) {
    return str.split('').reverse().join('');
    // split → array, reverse → reversed array, join → new string
}

// Test:
const str1 = 'hello';
const reversed1 = reverseString(str1);
console.log("\n=== reverseString ===");
console.log("reversed1:", reversed1);      // 'olleh'
console.log("str1 (original):", str1);      // 'hello' ← UNCHANGED!

// Proof that strings are immutable:
// str1[0] = 'z';  // This does NOTHING! Strings cannot be modified by index.
console.log("After trying str1[0] = 'z':", str1); // Still 'hello'!


// Pure Function 5: removeItem
// Returns NEW array with item at given index removed
// Original array must be untouched
function removeItem(arr, index) {
    return arr.filter((_, i) => i !== index);
    // filter creates new array, keeping only elements where index !== given index
}

// Test:
const arr1 = [1, 2, 3, 4];
const newArr1 = removeItem(arr1, 1);  // Remove element at index 1 (value: 2)
console.log("\n=== removeItem ===");
console.log("newArr1:", newArr1);        // [1, 3, 4]
console.log("arr1 (original):", arr1);  // [1, 2, 3, 4] ← UNCHANGED!

// Alternative implementation using slice (also pure):
function removeItemSlice(arr, index) {
    return [...arr.slice(0, index), ...arr.slice(index + 1)];
}

const newArr2 = removeItemSlice(arr1, 1);
console.log("\nremoveItemSlice result:", newArr2); // [1, 3, 4]
console.log("arr1 still:", arr1);                   // [1, 2, 3, 4] ← STILL UNCHANGED!
```
## OUTPUT:

<img width="578" height="735" alt="Screenshot 2026-06-14 123545" src="https://github.com/user-attachments/assets/223c4c4c-6d60-49f8-a42a-64eee7707a98" />

