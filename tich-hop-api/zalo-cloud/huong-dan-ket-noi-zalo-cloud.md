---
description: >-
  Để sử dụng được các dịch vụ Zalo Cloud trên CMC Telecom buộc các đối tác/khách
  hàng phải tiến hành liên kết ứng dụng (app) với cs-zns-zcc.cmctelecom.vn
---

# Hướng dẫn kết nối Zalo Cloud

{% hint style="info" %}
**Lưu ý**: CMC Telecom khuyên bạn nên sử dụng 2 ứng dụng riêng biệt cho 2 môi trường sandbox và prod để thuận tiện trong việc tích hợp API.
{% endhint %}

## **Bước 1**: Truy cập vào trang [Zalo developers](https://developers.zalo.me/)

## Bước 2: Truy cập vào ứng dụng mà trước đó bạn đã tạo

Chọn vào biểu tượng avatar tài khoản Zalo của bạn như hình

<figure><img src="../../.gitbook/assets/Screenshot 2024-03-05 142213.png" alt=""><figcaption></figcaption></figure>

Truy cập vào ứng dụng mà bạn muốn kết nối với CMC Telecom

<figure><img src="../../.gitbook/assets/Screenshot 2024-03-05 142432.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Lưu ý**: Nếu chưa có bạn có thể chọn "**Thêm ứng dụng mới**"
{% endhint %}

<figure><img src="../../.gitbook/assets/Screenshot 2024-03-05 142432 (1).png" alt=""><figcaption></figcaption></figure>

Nhập các thông tin theo yêu cầu. Chi tiết bạn có thể tham khảo [tài liệu](https://zalo.cloud/blog/huong-dan-tao-ung-dung-app-id-va-lien-ket-voi-zalo-oa-/kgua7vnkkvbyy88rma) này

<figure><img src="../../.gitbook/assets/Screenshot 2024-03-05 144621.png" alt=""><figcaption></figcaption></figure>

## Bước 3: Tiến hành "Xác thực domain"

> Mục đích của việc xác thực domain để bạn có thể cấu hình được link webhook do CMC Telecom cung cấp

Sau khi truy cập vào ứng dụng -> Xác thực domain -> Tùy thuộc vào môi trường bạn đang dùng mà điền thông tin domain sau:

* **Prod**: <mark style="color:green;">**api-zns-zcc.cmctelecom.vn**</mark> và <mark style="color:green;">**cmctelecom.vn**</mark>

<figure><img src="../../.gitbook/assets/Screenshot 2024-03-05 144741.png" alt=""><figcaption></figcaption></figure>

Bạn chọn "**Xác thực** **ngay**" để tiến hành xác thực.

<figure><img src="../../.gitbook/assets/Screenshot 2024-03-05 144930.png" alt=""><figcaption></figcaption></figure>

Chọn "Thêm thẻ meta vào trang chủ trang web của bạn" -> copy thẻ meta ở "Bước 1" rồi gửi cho CMC Telecom sau đó bấm "Xác thưc".

<figure><img src="../../.gitbook/assets/Screenshot 2024-03-05 145147.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Lưu ý**: Quá trình xác thực có thể mất đến 72 giờ để Zalo xét duyệt. Nếu trạng thái domain vẫn là Chưa được xác thực, bạn vui lòng chọn Xác thực lại lần nữa.
{% endhint %}

Domain được xét duyệt thành công sẽ được hiển thị ở phần "Danh sách domain xác thực"

<figure><img src="../../.gitbook/assets/Screenshot 2024-03-05 145421.png" alt=""><figcaption></figcaption></figure>

## Bước 4: Cấu hình webhook

> Việc cấu hình "Webhook URL" sẽ giúp cho CMC Telecom có thể nhận được các event Zalo trả về để xây dựng các báo cáo, lịch sử gửi tin, ... một cách chính xác, phục vụ cho nhu cầu của bạn

Sau khi [<mark style="color:green;">**xác thực domain thành công**</mark>](huong-dan-ket-noi-zalo-cloud.md#buoc-3-tien-hanh-xac-thuc-domain), bạn truy cập vào "**Webhook**" -> Copy thông tin "**OA Secret Key**" và gửi cho CMC Telecom.

<figure><img src="../../.gitbook/assets/Screenshot 2024-03-05 145715.png" alt=""><figcaption></figcaption></figure>

CMC Telecom sẽ tiến hành cập nhật "Secret Key" cho webhook sau đó sẽ thông báo lại với bạn để tiến hành thay đổi thông tin "**Webhook URL**"

* **Prod**: [https://api-zns-zcc.cmctelecom.vn/v1/zalo/Callback](https://api-zns-zcc.cmctelecom.vn/v1/zalo/Callback)

<figure><img src="../../.gitbook/assets/Screenshot 2024-03-05 145811.png" alt=""><figcaption></figcaption></figure>

Đối với trường hợp chưa có thông tin "**OA Secret Key**" thì bạn tiến hành thay đổi "Webhook URL" theo thông tin sau:

* **Prod**: [https://api-zns-zcc.cmctelecom.vn/v1/zalo/Callback](https://api-zns-zcc.cmctelecom.vn/v1/zalo/Callback)

<figure><img src="../../.gitbook/assets/Screenshot 2024-03-05 150045.png" alt=""><figcaption></figcaption></figure>

Sau khi cập nhật thành công bạn vui lòng cung cấp cho CMC Telecom thông tin "**OA Secrect Key**"

<figure><img src="../../.gitbook/assets/Screenshot 2024-03-05 145715 (1).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Lưu ý**: Trong thường hợp bạn **"Cập nhật webhook url"** không thành công -> hệ thống xuất hiện thông báo như hình thì vui lòng "[**Tiến hành xác thực domain**](huong-dan-ket-noi-zalo-cloud.md#buoc-3-tien-hanh-xac-thuc-domain)" cho đến khi domain được hiển thị ở phần "**Danh sách domain xác thực**"
{% endhint %}

<figure><img src="../../.gitbook/assets/Screenshot 2024-03-05 150234.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Lưu ý:** Nếu bạn reset hay thao tác dẫn đến "OA Secret Key" thì hãy cung cấp lại cho CMC Telecom.
{% endhint %}

Ở mục "**Danh sách sự kiện webhook**":&#x20;

* Nếu bạn sử dụng tính năng ZNS: bạn chỉ cần bật sự kiện "**Sự kiện tin nhắn đã được nhận**" và "**Sự kiện người dùng nhận thông báo ZNS**" như hình

<figure><img src="../../.gitbook/assets/image (106).png" alt=""><figcaption></figcaption></figure>

* Nếu bạn sử dụng ZNS Journey: bạn cần bật sự kiện "**Thông báo Journey hết hạn**" và "**Thông báo Journey được tính phí".**

<figure><img src="../../.gitbook/assets/image (107).png" alt=""><figcaption></figcaption></figure>

* Nếu bạn sử dụng tính năng **ZCC**: bạn cần bật sự kiện "**Sự kiện OA gửi yêu cầu thực hiện cuộc gọi đến người dùng / yêu cầu đã hết hạn**" và "**Sự kiện người dùng trả lời yêu cầu thực hiện cuộc gọi từ OA**"

<figure><img src="../../.gitbook/assets/image (108).png" alt=""><figcaption></figcaption></figure>

* Để xem được **danh sách người quan tâm** thì bạn cần bật sự kiện "**Sự kiện người dùng quan tâm Official Account**" và "**Sự kiện người dùng bỏ quan tâm Official Account**".

<figure><img src="../../.gitbook/assets/image (109).png" alt=""><figcaption></figcaption></figure>

* Để sử dụng được tính năng "**OA chat**" bạn cần bật các sự kiện liên quan đến "**Official Account**" và "**Người dùng**"

<figure><img src="../../.gitbook/assets/image (110).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (111).png" alt=""><figcaption></figcaption></figure>

## Bước 5: Thiết lập đ**ường dẫn yêu cầu cấp quyền**

> Mục đích của bước này để CMC Telecom có thông tin thực hiện liên kết ứng dụng của bạn với hệ thống CMC Telecom

{% hint style="info" %}
**Lưu ý**:&#x20;

* Đối với trường hợp khách hàng muốn "[Liên kết Official Account](../../#heading-h.xqvcf18atbns-1)" trên[ cs-zns-zcc.cmctelecom.vn](https://cs-zns-zcc.cmctelecom.vn/) thì cần thiết lập lại đường dẫn yêu cầu cấp quyền ở mục "Official Account Callback Url" theo thông tin sau:
  * Môi trường Prod: [https://api-zns-zcc.cmctelecom.vn/v1/zalo/OAuth](https://api-zns-zcc.cmctelecom.vn/v1/zalo/OAuth)
* Đối với trường hợp khách hàng muốn tích hợp API Zalo Cloud vào phần mềm hiện có thì có thể sử dụng Callback URL của chính bạn, Callback URL là nơi thực hiện xử lý để nhận được authorization code và state trả về sau khi thực hiện ủy quyền OA cho App.
{% endhint %}

<figure><img src="../../.gitbook/assets/Screenshot 2024-03-05 150428.png" alt=""><figcaption></figcaption></figure>
