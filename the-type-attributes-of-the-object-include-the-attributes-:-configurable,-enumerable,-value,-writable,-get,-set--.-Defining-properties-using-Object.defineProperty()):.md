- configurable: Xác định xem một thuộc tính có thể được định nghĩa lại hoặc loại bỏ thông qua toán tử delete hay không.
- enumerable: Chỉ ra rằng một thuộc tính sẽ được trả về trong vòng lặp for in
- writable: Chỉ định xem thuộc tính có thể thay đổi hay không.

🔢 Sample:

const object1 = {};

Object.defineProperty(object1, 'property1', {
  value: 42,
  writable: false
});

