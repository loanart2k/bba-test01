# Javascript: Function advance

## 1. Function expression: Gán function cho biến
Practice 1:
const sayHello = function(name) {
    return `Hello ${name}`;
};
console.log(sayHello("Loan"));
expected: Hello Loan

Practice 2:
const calculation = function(price, quantity, discount){
    return price * quantity - discount;
}
console.log(calculation(10, 4, 5));
expected: 35

## 2. Lambda function: Cách viét ngắn gọn của function bằng cách sử dụng dấu =>

const add = (a, b) => return a+b;
- Sử dụng { } nếu function có nhiều hơn 1 dòng

#### Một số cách viết khác của Lamda function:
- Không có tham số: const getRandom = () => Math.random();
- Một tham số: const square = x => x * x;

## 3. Anonymous function: Hàm không có tên, thường sử dụng để làm callback
setTimeout(function() {
    console.log("Timeout");
}, 1000);


# Playwright: 

## DOM

### 1. Definition
Document Object Model là mô hình đối tượng tài liệu, biểu diễn cấu trúc của một trang web dưới dạng cây đối tượng. Hiểu đơn giản HTML là mã nguồn, còn DOM là cấu trúc đối tượng mà trình duyệt tạo a khi đọc HTML.

### 2. Các thẻ tiêu chuẩn thường gặp 

#### 2.1. Thẻ cấu trúc cơ bản
<html> thẻ gốc của trang
<head> chứa metadata nhue tiêu đề website, hiển thị Google
<body> nội dung của cả website hiển thị
<div> khối chung
<span> inline container
<header> <footer> <nav> <section> thẻ ngữ nghĩa

#### 2.2. Thẻ Nội dung
<h1> đến <h6> tiêu đề
<p> đoạn văn
<a> link
<img> hình ảnh
<ul> <ol> <li> danh sách

#### 2.3. Thẻ form
<form> biểu mẫu
<input> ô nhập liệu
<button> nút bấm
<select> <option> dropdown
<textarea> vùng văn bản nhiều dòng

#### Other tags: https://material.playwrightvn.com/035-DOM-elements.html

## Selector
Có 3 loại selector thường dùng: xpath, css selector, playwright selector

### XPath
Ưu điểm:
- Dùng được trong hầu hết các trường hợp
- Đa dạng, có khả năng tìm các phần thử khó
Nhược điểm:
- Khai báo hơi dài
VD: //button[normalize-space() = 'Add to cart']
#### Các loại xpath selector
Có 2 loại:
- Tuyệt đối: đi dọc theo cây DOM, bắt đầu bởi 1 dấu /
- Tương đối: tìm dựa vào đặc tính, bắt đầu bởi 2 dấu //
=> Nên dùng loại tương đối

### CSS selector
Ưu điểm:
- Ngắn gọn, performance cao
Nhược điểm:
- Dùng cho các trường hợp dễ tìm
- Không linh hoạt bằng XPath
VD: .add-to-cart

### Playwright selector
Chỉ dùng riêng cho Playwright
Cú pháp ngắn gọn, không phụ thuộc vào cấu trúc DOM
VD: page.getByText("Add to cart");

### Khi nào thì dùng gì?
Thứ tự: Playwright selector > CSS Selector > XPath
Tuân thủ yêu cầu của dự án

## Playwright basic syntax

### test
Đơn vị cơ bản để khai báo một test case

### step
Đơn vị nhỏ bên trong test để khai báo từng step của test case

### navigate
await page.goto('url') dùng để chuyển trang

### locate
page.locator("<selector>") dùng để chọn phần tử trên trang

### click
Thực hiện các hành động click như human behavior
- single click: .click();
- double click: .dblclick();
- right click: .click({ button: 'right});
- click chuột kèm bấm phím khác: .click({
    modifiers: ['Shift'],
});

### input
Thực hiện hành động paste content vào 1 ô input
locator.fill("text");

### radio/ checkbox
const isChecked = page.locator("//input").isChecked();
page.locator("//input").check();
page.locator("//input").setChecked(false);

### select
await page.locator('//select[@id="country"]').selectOption({ label: 'USA'});

### upload file
await page.logcator("//input[@id='profile']").setInputFiles("<file-path>");