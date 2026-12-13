# Prototypes and Classes

Objects inherit through a **prototype chain**. A missing property is looked up on the prototype, then its prototype, until `null`.

```js
class Book {
  #views = 0;                    // private field
  constructor(title) { this.title = title; }
  view() { return ++this.#views; }
}
class Ebook extends Book {
  constructor(title, size) {
    super(title);                // required before using this
    this.size = size;
  }
}
Object.getPrototypeOf(Ebook.prototype) === Book.prototype; // true
```
Classes are mostly syntax over prototypes. Methods are shared on the prototype, not copied to each object.
