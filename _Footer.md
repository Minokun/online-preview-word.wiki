[TOC]
### 本项目是online-preview-word网站的后台服务，服务框架是

### 接口文档：

## **`出入登记`**
##### **接口调用请求说明**
>HTTP请求方式：post
>请求数据格式：Content Type:multipart/form-data
>URL：

##### **请求参数**
|参数名|必填|数据类型|说明|
|:-----  |:-------|:-----|-----|     
|user_name|Y| str | 姓名 |     
|record_date|Y|datetime|记录日期|
|out_time |Y| datetime |出车时间| 
|back_time|Y| datetime|归车时间|
|car| Y | str |车辆信息|
|remark| Y | str |评论留言|

##### **返回说明**
插入成功返回
```javascript
{
    "id":
}
```