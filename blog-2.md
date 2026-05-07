# How the Four Pillars of OOP Help Manage Logic and Reduce Complexity in Large-Scale TypeScript Projects

## Introduction
Object-Oriented Programming (OOP) is a programming paradigm that helps structure complex software into manageable pieces using classes and objects. In large-scale TypeScript projects, the four pillars of OOP—Inheritance, Polymorphism, Abstraction, and Encapsulation—help organize code, reduce duplication, and improve maintainability.

---

## 1. Inheritance
Inheritance allows a class to reuse properties and methods from another class. This reduces code duplication and improves code reusability.

```ts id="inheritance"
class Person {
  name: string;
  age: number;

  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }
}

class Student extends Person {
  grade: string;

  constructor(name: string, age: number, grade: string) {
    super(name, age);
    this.grade = grade;
  }
}


## 2. Polymorphism

Polymorphism allows different classes to use the same method name but behave differently based on the object. It helps reduce complexity by allowing one common interface to represent multiple forms of behavior.

```ts
class Animal {
  sound(): string {
    return "Some sound";
  }
}

class Dog extends Animal {
  sound(): string {
    return "Bark";
  }
}

class Cat extends Animal {
  sound(): string {
    return "Meow";
  }
}

## 3. Abstraction

Abstraction hides implementation details and exposes only the essential features. This reduces complexity for the user of the class.
abstract class Shape {
  abstract area(): number;
}

class Circle extends Shape {
  constructor(private radius: number) {
    super();
  }

  area(): number {
    return Math.PI * this.radius * this.radius;
  }
}
## 4. Encapsulation

Encapsulation restricts direct access to data and protects it using access modifiers. This ensures data integrity and security.
class BankAccount {
  private balance: number = 0;

  deposit(amount: number): void {
    this.balance += amount;
  }

  getBalance(): number {
    return this.balance;
  }
}
## Conclusion
The four pillars of OOP help developers manage complexity in large TypeScript projects by organizing code into reusable, modular, and secure structures. They improve readability, reduce duplication, and make applications easier to maintain and scale.