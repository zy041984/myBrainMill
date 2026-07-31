# 数学
[Matrix | Babylon.js Documentation](https://doc.babylonjs.com/typedoc/classes/BABYLON.Matrix)
矩阵应该是数学上矩阵的转置，因为说了vector是`1*3`的矩阵
调试结果，从0到15，0到3存储了数学上矩阵的第一列
[Quaternion | Babylon.js Documentation](https://doc.babylonjs.com/typedoc/classes/BABYLON.Quaternion)
四元数的构造函数`(x,y,z,w)`
[Babylon.js Playground](https://playground.babylonjs.com/#L49EJ7#54)
`BABYLON.Quaternion(0,-1,0,1).normalize()`

Matrix.PerspectiveFovLH函数计算的矩阵与DX和GL均不一样
# 坐标系方向左右手
从调用new BABYLON.AxesViewer(scene, 6);的结果看好像是左手坐标系，同Unity
# 长度单位
没见到说过
# 旋转顺序
[Rotation Conventions | Babylon.js Documentation](https://doc.babylonjs.com/features/featuresDeepDive/mesh/transforms/center_origin/rotation_conventions)
- 局部坐标系，数学上顺序YXZ
```
mesh.rotate(BABYLON.Axis.Y, yaw, BABYLON.Space.LOCAL);
mesh.rotate(BABYLON.Axis.X, pitch, BABYLON.Space.LOCAL);
mesh.rotate(BABYLON.Axis.Z, roll, BABYLON.Space.LOCAL);
```
或者`mesh.rotation = new BABYLON.Vector3(pitch, yaw, roll);`
获取四元数
`const yprQuaternion = BABYLON.Quaternion.RotationYawPitchRoll(yaw, pitch, roll);`

- 世界坐标系，数学上顺序YXZ
```
mesh.rotate(BABYLON.Axis.Z, gamma, BABYLON.Space.WORLD);
mesh.rotate(BABYLON.Axis.X, alpha, BABYLON.Space.WORLD);
mesh.rotate(BABYLON.Axis.Y, beta, BABYLON.Space.WORLD);
```
或者`mesh.rotation = new BABYLON.Vector3(alpha, beta, gamma);`
- 世界坐标系，数学上顺序ZXZ
```
mesh.rotate(BABYLON.Axis.Z, alpha, BABYLON.Space.WORLD);
mesh.rotate(BABYLON.Axis.X, beta, BABYLON.Space.WORLD);
mesh.rotate(BABYLON.Axis.Z, gamma, BABYLON.Space.WORLD);
```
或者`var abcQuaternion = BABYLON.Quaternion.RotationAlphaBetaGamma(alpha, beta, gamma);`
# 例子
用UI调整参数来设置投影矩阵Matrix.PerspectiveLH
[Matrix Explanatory PG | Babylon.js Playground](https://playground.babylonjs.com/#AV9X17#2)
用UI调整参数来设置投影矩阵Matrix.PerspectiveRH
[Matrix Explanatory PG | Babylon.js Playground](https://playground.babylonjs.com/#AV9X17#83)
好多动态的小球，测试性能
[Babylon.js Playground - #6HWS9M](https://playground.babylonjs.com/#6HWS9M)
# colyseus
支持多人游戏的第三方库
1.安装
`npm init colyseus-app ./babylonjs-multiplayer-server`
选择typescript
输入`C:\Users\Admin/.ssh/id_ecdsa`密码ddeevv

2.server
cd到`E:\work\babylon\tutorial-babylonjs-server-main\tutorial-babylonjs-server-main`
运行npm install，提示有些组件过期了，不用处理
运行npm start，能运行了

3.Client
打开nodejs的cmd
cd到`E:\work\babylon\tutorial-babylonjs-client-main\tutorial-babylonjs-client-main`
运行npm install，提示有些组件过期了，不用处理
运行npm start，能运行了

4.浏览器
新建浏览器，输入`http://localhost:2567`,可以打开colyseus的状态面板，显示当前game有几个client等信息
新建浏览器，输入`http://localhost:8080`,在开始菜单选择create，创建第一个玩家
新建浏览器，输入`http://localhost:8080`,在开始菜单选择join，创建第二个玩家
这样就两个client同在一个game中，在地面点击，两个浏览器窗口的小球位置可以同步了