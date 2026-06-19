---
description: >-
  To use Zalo Cloud services on CMC Telecom, partners/customers must link the
  application (app) to cs-zns-zcc.cmctelecom.vn
---

# Instructions for connecting Zalo Cloud

{% hint style="info" %}
**Note** : CMC Telecom recommends that you use 2 separate applications for 2 sandbox and prod environments for convenience in API integration.
{% endhint %}

### **Step 1** : Access the [Zalo developers page](https://developers.zalo.me/) <a href="#buoc-1-truy-cap-vao-trang-zalo-developers" id="buoc-1-truy-cap-vao-trang-zalo-developers"></a>

### Step 2: Access the application you previously created <a href="#buoc-2-truy-cap-vao-ung-dung-ma-truoc-do-ban-da-tao" id="buoc-2-truy-cap-vao-ung-dung-ma-truoc-do-ban-da-tao"></a>

Select your Zalo account avatar icon as shown.

<figure><img src="../../.gitbook/assets/image (19).png" alt=""><figcaption></figcaption></figure>

Access the application you want to connect to CMC Telecom

<figure><img src="../../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>

**Note** : If you don't have one, you can select " **Add new app** "

<figure><img src="../../.gitbook/assets/image (52).png" alt=""><figcaption></figcaption></figure>

Enter the required information. For details, please refer to this [document .](https://zalo.cloud/blog/huong-dan-tao-ung-dung-app-id-va-lien-ket-voi-zalo-oa-/kgua7vnkkvbyy88rma)

<figure><img src="../../.gitbook/assets/image (22).png" alt=""><figcaption></figcaption></figure>

### Step 3: Proceed to "Domain authentication" <a href="#buoc-3-tien-hanh-xac-thuc-domain" id="buoc-3-tien-hanh-xac-thuc-domain"></a>

> The purpose of domain authentication is so that you can configure the webhook link provided by CMC Telecom.

After accessing the application -> Domain authentication -> Depending on the environment you are using, fill in the following domain information:

* **Prod** : **api-zns-zcc.cmctelecom.vn** and **cmctelecom.vn**

<figure><img src="../../.gitbook/assets/image (24).png" alt=""><figcaption></figcaption></figure>

You select " **Verify now** " to proceed with authentication.

<figure><img src="../../.gitbook/assets/image (25).png" alt=""><figcaption></figcaption></figure>

Select "Add meta tag to your website homepage" -> copy the meta tag in "Step 1" and send it to CMC Telecom then click "Verify".

<figure><img src="../../.gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>

**Note** : The verification process may take up to 72 hours for Zalo to review. If the domain status is still Unverified, please select Verify again.

Successfully approved domains will be displayed in the "Verified Domain List" section.

<figure><img src="../../.gitbook/assets/image (29).png" alt=""><figcaption></figcaption></figure>

### Step 4: Configure webhook <a href="#buoc-4-cau-hinh-webhook" id="buoc-4-cau-hinh-webhook"></a>

> Configuring "Webhook URL" will help CMC Telecom receive Zalo events returned to build reports, message sending history, ... accurately, serving your needs.

After [**successfully verifying the domain**](instructions-for-connecting-zalo-cloud.md#buoc-3-tien-hanh-xac-thuc-domain) , you access " **Webhook " -> Copy the " OA Secret Key** " information and send it to CMC Telecom.

<figure><img src="../../.gitbook/assets/image (28).png" alt=""><figcaption></figcaption></figure>

CMC Telecom will update the "Secret Key" for the webhook and then notify you to change the " **Webhook URL** " information.

* **Prod**: [https://api-zns-zcc.cmctelecom.vn/v1/zalo/Callback](https://api-zns-zcc.cmctelecom.vn/v1/zalo/Callback)

<figure><img src="../../.gitbook/assets/image (32).png" alt=""><figcaption></figcaption></figure>

In case you do not have " **OA Secret Key** " information, you proceed to change the "Webhook URL" according to the following information:

* **Prod**: [https://api-zns-zcc.cmctelecom.vn/v1/zalo/Callback](https://api-zns-zcc.cmctelecom.vn/v1/zalo/Callback)

<figure><img src="https://zns-zcc-cmctelecom.gitbook.io/~gitbook/image?url=https%3A%2F%2F657837645-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FgrAX5izkQ9Ao8d2vFmiG%252Fuploads%252FuC7ZrGDzZ5yPioNxfvt7%252FScreenshot%25202024-03-05%2520150045.png%3Falt%3Dmedia%26token%3D552198d5-fb60-4725-b7eb-7464691d04a0&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=ffae95f1&#x26;sv=2" alt=""><figcaption></figcaption></figure>

After successfully updating, please provide CMC Telecom with the " **OA Secrect Key** " information.

<figure><img src="../../.gitbook/assets/image (30).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Note** : In case your **"Update webhook url"** fails -> the system displays a message as shown, please " [**Proceed to verify domain**](instructions-for-connecting-zalo-cloud.md#buoc-3-tien-hanh-xac-thuc-domain) " until the domain is displayed in the " **List of verified domains** " section.
{% endhint %}

<figure><img src="../../.gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>

**Note:** If you reset or perform any operation that leads to "OA Secret Key", please provide it to CMC Telecom.

In the " **Webhook event list** " section:

* If you use ZNS feature: you just need to enable " **Message received event** " and " **ZNS notification received user event** " as shown

<figure><img src="../../.gitbook/assets/image (33).png" alt=""><figcaption></figcaption></figure>

* If you use ZNS Journey: you need to enable the events " **Journey Expired Notification** " and " **Journey Charged Notification".**

<figure><img src="../../.gitbook/assets/image (34).png" alt=""><figcaption></figcaption></figure>

* **If you use ZCC** feature : you need to enable " **OA event sends call request to user / request expired** " and " **User event responds to call request from OA** "

<figure><img src="../../.gitbook/assets/image (35).png" alt=""><figcaption></figcaption></figure>

* To see **the list of interested people** , you need to enable the events " **User interested Official Account** " and " **User uninterested Official Account** ".

<figure><img src="../../.gitbook/assets/image (38).png" alt=""><figcaption></figcaption></figure>

* To use the " **OA chat** " feature, you need to enable events related to " **Official Account** " and " **User** ".

<figure><img src="../../.gitbook/assets/image (39).png" alt=""><figcaption></figcaption></figure>

### Step 5: Set up the **path to request permission** <a href="#buoc-5-thiet-lap-duong-dan-yeu-cau-cap-quyen" id="buoc-5-thiet-lap-duong-dan-yeu-cau-cap-quyen"></a>

> The purpose of this step is for CMC Telecom to have information to link your application with the CMC Telecom system.

{% hint style="info" %}
**Note** :

* In case the customer wants to " [Link Official Account](../../#link-zalo-official-account) " on [cs-zns-zcc.cmctelecom.vn](https://cs-zns-zcc.cmctelecom.vn/) , it is necessary to reset the permission request path in the "Official Account Callback Url" section according to the following information:
  * Prod environment: [https://api-zns-zcc.cmctelecom.vn/v1/zalo/OAuth](https://api-zns-zcc.cmctelecom.vn/v1/zalo/OAuth)
* In case customers want to integrate Zalo Cloud API into existing software, they can use their own Callback URL. The Callback URL is where processing is performed to receive the authorization code and the state returned after performing OA authorization for the App.
{% endhint %}

<figure><img src="../../.gitbook/assets/image (31).png" alt=""><figcaption></figcaption></figure>
