# Immutable

[link](https://dev.to/glebec/four-ways-to-immutability-in-javascript-3b3l)

## プリミティブは Immutable

- undefined
- null
- boolean
- string
- symbol

## プリミティブ以外は Mutable

```js
const obj = {};
const arr = [];
const fnc = () => {};

obj.mutated = true;
arr.mutated = true;
fnc.mutated = true;

console.log(obj.mutated, arr.mutated, fnc.mutated); // true x 3
```

※const は再代入のみ防ぐ

```js
const arr = [];
arr = [1, 2]; // error
```

## Simple Insert

### Spread Syntax

```js
const obj1 = { type: "data" };
const arr1 = [1, 2, 3];

const obj2 = { ...obj1, subtype: "stuff" }; // adds a key-val pair
const arr2 = [...arr1, "cheese"]; // adds an element

console.log(obj1, obj2);
// Object {type: "data"}, Object {subtype: "stuff", type: "data"}

console.log(arr1, arr2);
// [1, 2, 3], [1, 2, 3, "cheese"]
```

## Simple Update

### Spread Syntax

```js
const obj1 = { type: "data", age: 55 };
const obj2 = { ...obj1 }; // copied obj1
obj2.age = obj1.age + 1; // modified age
/*
 * obj2の省略記法
 * const obj3 = { ...obj1, age: obj1.age + 1 }
 */

console.log(obj1, obj2);
// {type:'data', age: 55}, {type:'data', age:56}
```

## Simple Delete

```js
const arr = ["red", "orange", "yellow", "green", "blue", "indigo", "violet"];
const newArrA = [...arr];
newArrA.splice(2, 1);
/*
 * [pattern-1]
 * const newArrA = [...arr.slice(0, 2), ...arr.slice(3)]
 *
 * [pattern-2]
 * const newArrA = arr.filter(color => color !== 'yellow')
 */

console.log(arr, newArrA);
```

## Complex


#### ペットのリストにウサギを追加
```js
const dino = {
  name: 'Denver',
  type: 'dinosaur',
  friends: [
    {
      name: 'Wally',
      type: 'human',
      pets: [
        {
          name: 'Rocky',
          type: 'dog'
        }
      ]
    },
    {
      name: 'Casey',
      type: 'human'
    }
  ]
}


const updatedDino = {
  ...dino,
  friends: [
    {
      ...dino.friends[0],
      pets: [
          ...dino.friends[0].pets, 
          { name: 'Ears', type: 'rabbit' }
      ]
    },
    ...dino.friends.slice(1)
  ]
}
console.log(dino, updatedDino)

// Object
//     name: "Denver"
//     type: "dinosaur"
//     friends: [
//         Object {name: "Wally", pets: [], type: "human"}, 
//         Object {name: "Casey", type: "human"}
//     ]


// Object
//     name: "Denver"
//     type: "dinosaur"
//     friends: [
//         Object {name: "Wally", pets: [, ], type: "human"}, 
//         Object {name: "Casey", type: "human"}
//     ]
```


const dino = {
  name: 'Denver',
  type: 'dinosaur',
  friends: [
  'sam1', 'sam2'
  ]
}

/* const updDino = {
  ...dino,
  friends: [...dino.friends]
} */
const updDino = {
	...dino,
  friends: dino.friends.map(friend => friend)
}

updDino.friends[0] = 'change'

console.log(dino, updDino)