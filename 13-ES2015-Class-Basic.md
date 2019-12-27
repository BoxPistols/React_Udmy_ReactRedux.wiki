```js

class Human {
  constructor(name, age){
    this.name = name;
    this.age = age;    
  }
  callMyProfile(){
    document.write(`<br>${this.name}: ${this.age}才`);
  }
}

// const nakanishi = new Human("中にし", 23);
// console.log(nakanishi.name, nakanishi.age);
// document.write(nakanishi.name, nakanishi.age);

const tanaka = new Human("たなか", 32);
// document.write(`<br><br>${tanaka.name} <br> ${tanaka.age}`);
tanaka.callMyProfile();

const Sato = new Human("佐藤", 40);
Sato.callMyProfile();
```