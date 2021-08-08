- configurable: Chỉ định xem thuộc tính có thể bị xóa hoặc thay đổi hay không.
- enumerable: Chỉ định xem thuộc tính có thể được trả về trong vòng lặp hay không.
- writable: Chỉ định xem thuộc tính có thể thay đổi hay không.

🔢 Sample:

const object1 = {};

Object.defineProperty(object1, 'property1', {
  value: 42,
  writable: false
});

