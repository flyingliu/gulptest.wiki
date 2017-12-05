


### VR秀交互接口

https://scene.aoliliya.com/scene/mobile/123456



### 约定方法名： 

* longPress	//长按事件
* getGroups	//获取列表分组
* setViewLook  	   
* setView
* getPosition
* changeSpace  	// 切换场景 {effectId: 8, spaceId: "58"}
* defaultEffect   // 获取默认特效列表
* clickhotspot //点击图文热点进入编辑模式，返回数据{flag:3,hotspotId: 734, atv: "19.89530065403592", ath: "138.2407753461409", iconId: 1, title: "你在哪里上班", …}


**约定热点类型：**

* 外链:1
* 链接器：2
* 图文热点：3




### 获取热点位置
vr.getPosition()

### 发布热点：
vr.release()


### 取消发布热点：
vr.cancelRelease()

-------------------------------

### 设置特效：
vr.setEffect(data)



特效数据格式为：
`    data = {`
        `"id": 19,`
        `"name": "我的铃铛",`
        `"mode": "image",`
        `"imageurl": "/group1/M00/01/23/rBCgUFmT406AaOcGAAAOQkP8Ex8152.png",`
        `"imagescale": "1.0",`
        `"flakes": "200",`
        `"color": "",`
        `"floor": "0.7",`
        `"speed": "1.5",`
        `"spreading": "1.0",`
        `"shake": "1.0",`
        `"speedvariance": "2.0",`
        `"wind": "0.0",`
        `"winddir": "",`
        `"rainwidth": "",`
        `"rainalpha": "",`
        `"type": 1,`
        `"createdDate": 1502864217000,`
        `"modifiedDate": 1502864217000,`
        `"createdId": 1`
    `}`

### 关闭特效：
vr.setEffect(0)

--------------------------


### 设置初始视角

vr.setViewLook()    
返回：{vlookat: -9.346370725410788, hlookat: 484.7424773792524}


### 设置焦距范围
vr.setView(for,min,max)
返回： {fov: 55, fovMin: 50, fovMax: 60}

### 获取视角
vr.getView()
返回： {fov: 70.48998275016191, min: 20, max: 120, ath: 72.81952502293528, atv: 9.080420535189136}

### 切换子场景：
vr.loadSpace(spaceId)

### 热点数据更新
vr.updata(data)

data的格式为一个对象， flag这个字段为必传项，其余的有更新的都需要传过来，也就是新的值会覆盖以前的值，如果没有更改的项非必传。
``` javascript
    data = {
       flag:2,    
       title:"大师傅地方",
       iconId:17
    }
```
### 热点删除
`vr.removeHotspot(flag)`

参数为热点类型 1，2，3 ，如：vr.removeHotspot(1)，这个执行循序为点击某个热点后，才能找到相应的热点并删除。

### 热点发布
vr.release(data);

data的格式为一个对象， flag这个字段为必传项。
``` javascript
data = {
    ath:"-159.80212354750535",
    atv:"23.82909908863683",
    flag:2,
    hotspotId:"800",
    title:"大师傅地方",
    iconId:17
}
```

### 取消热点发布
`vr.cancelRelease()`

###  名片认证
https://vr.aoliliya.com/strategy/page?cardId=1#/authenticationUrl

###  数据统计
https://vr.aoliliya.com/strategy/page?cardId=1#/countUrl

### 订单记录列表(包含功能和模板记录，可路由至详情)
https://vr.aoliliya.com/strategy/page?cardId=1#/orderListUrl

### 功能详情
https://vr.aoliliya.com/strategy/page?cardId=1#/functionDetailUrl/:id

### 模板详情
https://vr.aoliliya.com/strategy/page?cardId=1#/templateDetailUrl/:id








