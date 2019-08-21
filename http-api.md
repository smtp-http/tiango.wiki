# http api
API基于HTTP协议JSON RPC，其请求方法必须是POST。 它的URL是：/，Content-Type是：application / json

## api 概述

#### 请求

method: method，String
params: parameters，Json Array or object
id: Request id, Integer


#### 应答

result: null for failure
error: Json object，null for success，non-null for failure
code: error code
message: error message
id: Request id, Integer


常见 error code:

1: invalid argument
2: internal error
3: service unavailable
4: method not found
5: service timeout



## 实时数据（real time data）API

#### 产品信息
method: ProductInformation

http请求：
post  /api/v1/productinformation

example:
请求body:
```json
{
  "req_id":1,
  "data":{
      "DomSupplier":"公司A",
      "DpSupplier":"公司B",
      "ProductCn":2395739,
      "LRstationDifference":"wfa1w35",
      "A_B":3.1242,
      "B_D":31.315,
      "E_F":8.2243,
      "G_H":9.29843,
      "Result":true,
      "Angle":32.0,
      "SizeA":54.2,
      "SizeB":253.5,
      "SizeC":87.2,
      "SizeD":67.5,
      "SizeE":65.3,
      "SizeF":36.8,
      "SizeG":65.8,
      "SizeH":53.0
  }
}
```
应答body:
```json
{
  "req_id":1,
  "rescode":0,
  "result":null
}
```


#### DP尺寸
method: dpsize

http请求：
post  /api/v1/dpsize

example:
请求body:
```json
{
  "req_id":1,
  "result":"OK",
  "data":{
      "DomSupplier":"公司A",
      "DpSupplier":"公司B",
      "ProductCn":2395739,
      "LRstationDifference":"wfa1w35",
      "Length":523.00,
      "Width":342.10,
      "LongSideAngle":320.0,
      "ShortSideAngle":78.0,
      "Angle1":33.2,
      "Angle2":89.2,
      "Angle3":23.43,
      "Angle4":903.325,
      "DX":234.5,
      "DY":35.2,
      "DR":27.09
  }
}
```
应答body:
```json
{
  "req_id":1,
  "rescode":0,
  "result":null
}
```




#### Dom尺寸

method: domsize

http请求：
post  /api/v1/domsize

example:
请求body:
```json
{
  "req_id":1,
  "result":"NG",
  "data":{
      "DomSupplier":"公司A",
      "DpSupplier":"公司B",
      "ProductCn":2395739,
      "LRstationDifference":"wfa1w35",
      "Length":523.00,
      "Width":342.10,
      "LongSideAngle":320.0,
      "ShortSideAngle":78.0,
      "Angle1":33.2,
      "Angle2":89.2,
      "Angle3":23.43,
      "Angle4":903.325,
      "DX":234.5,
      "DY":35.2,
      "DR":27.09
  }
}
```
应答body:
```json
{
  "req_id":1,
  "rescode":0,
  "result":null
}
```


## 参数更新（Param update）API

#### 吸料引导参数
method: param_material_input_guidance 

http请求：
post  /api/v1/param_material_input_guidance

example:
请求body:
```json
{
  "req_id":1,
  "data":{
        "PhotoDelay":3.24,
        "CompensationX1":8.1,
        "CompensationY1":3.0,
        "CompensationR1":7.0,
        "CompensationX2":7.0,
        "CompensationY2":7.0,
        "CompensationR2":7.0,
        "CompensationX3":7.0,
        "CompensationY3":7.0,
        "CompensationR3":7.0,
        "CompensationX4":7.0,
        "CompensationY4":7.0,
        "CompensationR4":7.0,
        "MaterialInputReferenceX":7.0,
        "MaterialInputReferenceY":7.0,
        "MaterialInputReferenceZ":7.0,
        "MaterialInputReferenceR":7.0,
        "FallingInitialSpeed":7.0,
        "FallingAcceleration":7.0,
        "FallingDeceleration":7.0,
        "FallingSpeed":7.0,
        "PutOnTableInitialSpeed":7.0,
        "PutOnTableAcceleration":7.0,
        "PutOnTableDeceleration":7.0,
        "PutOnTableSpeed":7.0,
        "MaterialInputDelay":7.0
  }
}
```
应答body:
```json
{
  "req_id":1,
  "rescode":0,
  "result":null
}
```


#### 送料参数

method: param_send_material

http请求：
post  /api/v1/param_send_material


example:
请求body:
```json
{
  "req_id":1,
  "data":{
               "SendMaterialSpeed" :  0.7,
        "StopDelay" :  0.7,
        "FitBenchmarkX" :  0.7,
        "FitBenchmarkY" :  0.7,
        "FitBenchmarkZ" :  0.7,
        "FitBenchmarkR" :  0.7,
        "CameraHeight" :  0.7,
        "FitCompensationX" :  0.7,
        "FitCompensationY" :  0.7,
        "FitCompensationZ" :  0.7,
        "FitCompensationR" :  0.7,
        "RemoveFitInitialSpeed" :  0.7,
        "RemoveFitAcceleration" :  0.7,
        "RemoveFitDeceleration" :  0.7,
        "RemoveFitSpeed" :  0.7,
        "ReturnInitialSpeed" :  0.7,
        "ReturnAcceleration" :  0.7,
        "ReturnDeceleration" :  0.7,
        "ReturnSpeed" :  0.7,
        "GotoPhotoInitialSpeed" :  0.7,
        "GotoPhotoAcceleration" :  0.7,
        "GotoPhotoDeceleration" :  0.7,
        "GotoPhotoSpeed" :  0.7,
        "FitInitialSpeed" :  0.7,
        "FitAcceleration" :  0.7,
        "FitDeceleration" :  0.7,
        "FitSpeed" :  0.7,
        "PutOnTableInitialSpeed" :  0.7,
        "PutOnTableAcceleration" :  0.7,
        "PutOnTableDeceleration" :  0.7,
        "PutOnTableSpeed" :  0.7,
        "BlowingHeight" :  0.7,
        "AdjustmentTimes"  : 700
  }
}
```
应答body:
```json
{
  "req_id":1,
  "rescode":0,
  "result":null
}
```



## 参数设置

#### 设置系统参数
method: sys_param_set

http请求：
post  /api/v1/sys_param_set


example:
请求body:
```json
{
  "req_id":1,
  "data":{
        "LowerTolerance" :  -4.7,
        "UpperTolerance" :  5.2,
        "MailAddr" :  "zhangsan@163.com",
        "Code" :  "123456",
        "SmtpServer" :  "smtp@163.com",
        "YieldThresholdValue" :  0.998
  }
}

```


应答body:
```json
{
  "req_id":1,
  "rescode":0,
  "result":null
}
```

#### 获取系统参数
method: sys_param_get

http请求：
post  /api/v1/sys_param_get


example:
请求body:
```json
{
  "req_id":1,
  "data":null
}

```


应答body:
```json
{
  "req_id":1,
  "rescode":0,
  "result":{
        "LowerTolerance" :  -4.7,
        "UpperTolerance" :  5.2,
        "MailAddr" :  "zhangsan@163.com",
        "Code" :  "123456",
        "SmtpServer" :  "smtp@163.com",
        "YieldThresholdValue" :  0.998
  }
}
```


## 分析结果

#### 同心率统计分析（Concentric rate statistical analysis）
method: concentric_rate

http请求：
post  /api/v1/concentric_rate


example:
请求body:
```json
{
  "req_id":1,
  "data":{
       "duration":120
  }
}

```
duration 单位（分钟）


应答body:
```json
{
  "req_id":1,
  "rescode":0,
  "result":{
        "Count":1000,
        "A_B" :  100,
        "AB_Cpk" : 1.022,
        "C_D" :  12,
        "CD_Cpk" : 2.01,
        "E_F" :  120,
        "EF_Cpk" : 0.121,
        "G_H" :  300,
        "GH_Cpk" : 3.193,
        "Yield" : 0.98
  }
}
```


#### Domsize and dpsize统计分析（domsize and dpsize statistical analysis）
method: domsize_dpsize_count

http请求：
post  /api/v1/domsize_dpsize_count


example:
请求body:
```json
{
  "req_id":1,
  "data":{
       "duration":120
  }
}

```
duration 单位（分钟）


应答body:
```json
{
  "req_id":1,
  "rescode":0,
  "result":{
        "DomCount":1000,
        "DomOkTotal" :  100,
        "DpCount":800,
        "DpOkTotal":120
  }
}
```


#### Carrier and Point 良率统计（Carrier and Point yield statistical）
method: carrier_point_yield

http请求：
post  /api/v1/domsize_dpsize_count


example:
请求body:
```json
{
  "req_id":1,
  "data":{
       "duration":120,
       "CarrierCode":"sn122424977",
       "StationNo":5
  }
}

```
duration 单位（分钟）


应答body:
```json
{
  "req_id":1,
  "rescode":0,
  "result":{
        "Count":1000,
        "Yield":0.998
  }
}
```


