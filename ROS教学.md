## **1.1 创建工作空间**

```text
mkdir -p ~/test_ws/src
cd ~/test_ws/
catkin_make
```

其中test_ws就是我们创建的工作空间的名称，src是放置功能包的文件夹，也就是我们编写的各类源代码文件就是放置在src下，catkin_make则是对创建的工作空间进行编译，具体原理可以不用管。唯一需要注意的是，目前我们的Ubuntu系统中python版本是python 2，而最新的python版本是python 3

在编译完工作空间之后，需要source一下，来让工作空间中的环境变量生效。

```text
source devel/setup.bash
```

source完之后，仅对本次开启的终端窗口有效。以后每次打开一个终端需要重新source一下，因此下面在终端键入

```text
echo "source ~/test_ws/devel/setup.bash" >> ~/.bashrc
```

这样环境变量就可以在所有终端中有效了。

为确保环境变量已经生效，键入一下命令检查

```text
echo $ROS_PACKAGE_PATH
```

出现以下命令行，则说明环境变量已经生效

```text
/home/mowenbot/test_ws/src:/opt/ros/melodic/share
```

## 1.2 创建功能包**

功能包一定要创建在工作空间下

```text
cd ~/test_ws/src
catkin_create_pkg beginner_tutorials std_msgs rospy roscpp
```

创建完包之后，回到工作空间根目录

```text
cd ~/test_ws
```

进行编译

```text
catkin_make
```

在创建完功能包之后，就可以进行源代码的编写了，但是目前我们尚不清楚ROS平台的机制，还无法动手写代码。

## **1.3 小海龟**

首先我们需要知道的一件事情是，在ROS中，所有的节点都需要通过ROS Master进行管理，节点其实就是进程，只不过在ROS 1中给它起了个名字叫节点。

打开一个终端，键入

```text
roscore
```

如果没有报错的话，master已经启动起来了。需要注意的是，这个终端窗口不能关闭，关闭这个终端就等于终止了master。

再打开一个终端，键入

```text
rosrun turtlesim turtlesim_node
```

如果没有出现意外的话，此时界面上应该出现了一只小海龟，这就是ROS的吉祥物。需要注意，每次启动小海龟，小海龟的样子都不一样，这是正常现象。

再开一个终端，键入

```text
rosnode list
```

会出现如下结果

```text
/rosout
/turtlesim
```

先不必理会第一个节点，只需要关注第二个/turtlesim，这就是小海龟这个进程的节点名称。ROS提供了命名重映射功能

关闭之前的小海龟，重新键入

```text
rosrun turtlesim turtlesim_node __name:=my_turtle
```

再次查看节点，会显示

```text
/my_turtle
/rosout
/turtlesim


/my_turtle的出现，说明我们成功使用了命名重映射功能，改变了小海龟节点的名称。但是我们还发现，之前的/turtlesim并没有消失，但明明我们已经关闭了刚才的第一只小海龟。这是ROS中节点的“假死”现象，即节点虽然已经关闭了，但是仍然能被搜索到，需要采用以下命令进行清理


rosnode cleanup
```

发现假死节点后，会提示是否继续，按Y并回车，再次查看节点，假死节点就消失不见了。

通过这个简单的例子，不难理解ROS中的节点所代表的含义。

## **1.4 话题topic**

ROS提供了话题topic作为最主要的通讯机制。

还是通过小海龟来理解topic通讯机制。

首先启动ROS Master，再启动一只小海龟。

再打开一个新终端，键入

```text
rosrun turtlesim turtle_teleop_key
```

把光标放在这个终端内，通过方向键就可以控制小海龟的运动。

查看当前节点，就可以发现，这个键盘控制也是一个节点。那么这两个节点之间是如何通讯的呢？我们可以通过ROS自带的一些工具来理解这件事。

打开一个新终端，键入

```text
rosrun rqt_graph rqt_graph
```

rqt是ROS自带的一种图形化工具，可以呈现节点之间的通讯关系。按回车之后，会弹出如下界面

![](https://pic1.zhimg.com/80/v2-aac26554b611914eeb098c66fd811178_1440w.webp)

这张图说明的是，/teleop_turtle这个节点，通过/turtle1/cmd_vel这个话题，来实现了对/turtlesim节点的控制。这么说其实不太准确，更准确的说法是，/teleop_turtle这个节点将按下的方向键信息发布到/turtle1/cmd_vel这个话题，而/turtlesim节点订阅了/turtle1/cmd_vel这个话题。topic本质上是一种异步通讯，也就是说发布消息的节点并不在乎有没有其他节点接收到它发布的消息，而订阅消息的节点也同样不在乎接收到的消息来自于哪个节点。

同样的，我们可以键入如下命令，来查看当前存在的话题名称

```text
rostopic list
```

可以通过如下命令，查看话题类型

```text
rostopic type /turtle1/cmd_vel
```

结果显示

```text
geometry_msgs/Twist
```

这个类型似乎跟我们预期的不太一样，看起来很奇怪。这其实是ROS自带的一种标准消息类型，有点类似于C语言中的结构体。通过一下命令，可以查看这个消息类型的具体形式

```text
rosmsg show geometry_msgs/Twist
```

结果显示如下

```text
geometry_msgs/Vector3 linear
  float64 x
  float64 y
  float64 z
geometry_msgs/Vector3 angular
  float64 x
  float64 y
  float64 z
```

不难理解，这个消息类型其实定义的就是三个线速度和三个角速度。ROS还有很多标准格式的消息，当这些标准格式都不满足使用需求时，我们还可以自定义消息类型。

## **1.5 发送pub**

了解了topic通讯机制后，不难理解，其实按下方向键就是发送了一些消息给指定的话题，那么不通过方向键而是直接发送消息给话题，可以实现小海龟的运动吗？显然是可以的，下面就让我们进行尝试。

运行roscore，再启动一只小海龟。再打开一个新终端，键入以下命令

```text
rostopic pub /turtle1/cmd_vel geometry_msgs/Twist "linear:
  x: 0.0
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 2.0" 
```

回车之后，会发现小乌龟原地转了一下，这说明我们发送的信息已经被小海龟接收到了。

如果我们想让小乌龟一直运动，就需要以固定频率发送消息，即

```text
rostopic pub -r 1 /turtle1/cmd_vel geometry_msgs/Twist "linear:
  x: 0.0
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 2.0" 
```

大家可能会觉得这种命令行输入的方式非常繁琐，效率不高。为此，ROS的rqt工具箱也提供了图形化的消息发送工具。

键入如下命令

```text
rosrun rqt_publisher rqt_publisher
```

在弹出窗口中，选择对应topic和消息类型，设置发送频率，点击+即可。在下方窗口中，勾选刚刚创建的消息，消息就开始以设定频率发送到指定话题。

## **1.6 服务service**

很多时候，我们并不强调数据之间的频繁交换，而是更注重数据之间的同步性。因此，ROS提供了service通讯机制。通讯的两方中，一方作为客户端，向服务端发送请求，而另一方的服务端收到请求后，就会进行数据处理，然后发送回应给客户端。例如，客户端发了2个数字给服务端，服务端根据接收到的数据，进行求和运算，并将结果返回给客户端。

以小海龟为例，启动roscore，启动一只小海龟，在新的终端里键入

```text
rosservice call /spawn "x: 1.0
y: 0.0
theta: 0.0
name: "turtle2""
```

可以发现，窗口中又出现了一只小海龟，这就是一种service。

## **1.7 参数parameter**

ROS提供的parameter机制，可以简单理解为配置环境所需要的参数。以小海龟为例，我们可以通过rosparam set设置仿真窗口的rgb值，从而改变仿真窗口的背景颜色。通过rosparam get可以获取当前小海龟的各种参数。

## **1.8 Launch**

到目前为止，很多读者可能会觉得每次启动小海龟的操作比较繁琐，要先启动roscore再启动小海龟。除此之外，当启动大量节点时，通过终端一个个的启动是不现实的。为此，ROS提供了roslaunch，能够实现同时启动多个节点。同时，通过roslaunch启动节点时，不必提前单独开启roscore。

例如，我们可以通过创建一个launch文件来同时启动一只小海龟和键盘控制节点。首先来到我们之间创建的工作空间~/test_ws/src，进入某个package中，这里我们的功能包名称是beginner_tutorials。在当前路径下打开终端，创建launch文件夹。

```text
mkdir launch
cd launch
```

创建一个名为turtle_ctrl.launch的文件

```text
touch turtle_ctrl.launch
```

打开gedit对其进行编写

```text
gedit turtle_ctrl.launch
```

```text
<launch>
    <node pkg="turtlesim" type="turtlesim_node" name="turtle1"/>
    <node pkg="turtlesim" type="turtle_teleop_key" name="key_ctrl"/>
</launch>
```

在编写代码的时候需要注意，我们可以先将这个文件的后缀改为.xml，这样的好处是写代码时有自动代码补全，写完之后再将其后缀改回.launch。

新开一个终端，键入

```text
roslaunch beginner_tutorials turtle_ctrl.launch
```

可以发现一只小海龟启动了起来，同时我们可以通过方向键控制小海龟的运动。此外，我们不需要单独启动roscore。

这就是一个非常简单的launch文件的实现，在launch文件中还有更多的格式、参数等可以定义，后面用到再具体学习。

## **1.9 自定义消息**

在ROS中，话题通讯机制和服务通讯机制所用的消息类型是不同的，前者消息类型的后缀是.msg，而后者消息类型的后缀是.srv，下面分别介绍。

注：很多时候是把msg（srv）文件夹建立在含有节点的功能包内的，即当前功能包调用该功能包下的头文件。而这样做其实并不好，当其他功能包需要调用该自定义消息的时候，会同时调用包含该自定义消息的功能包内的其他节点。因此，最好的做法是单独建一个功能包用来存放msg和srv文件夹。

### 1.9.1 自定义话题消息msg

首先创建一个功能包

```text
cd ~/test_ws/src
catkin_create_pkg my_msg_srv std_msgs rospy roscpp
cd ~/test_ws
catkin_make
```

自定义的msg单独保存在msg文件夹下，因此首先创建一个msg文件夹

```text
roscd my_msg_srv 
mkdir msg
cd msg
```

再创建一个Person_alone.msg

```text
touch Person_alone.msg
```

需要注意，定义消息类型时，名称尽量首字母大写。

```text
gedit turtle_ctrl.launch
```

```text
string name
uint8 age
```

msg中的类型格式是ROS独有的，跟编程语言无关，这里仅做简单演示，更多的格式可以再具体了解。

| Primitive Type | C++           | Python2 / Python3 |
|:--------------:|:-------------:|:-----------------:|
| bool           | uint8_t       | bool              |
| int8           | int8_t        | int               |
| uint8          | uint8_t       | int               |
| int16          | int16_t       | int               |
| uint16         | uint16_t      | int               |
| int32          | int32_t       | int               |
| uint32         | uint32_t      | int               |
| int64          | int64_t       | long int          |
| uint64         | uint64_t      | long int          |
| float32        | float         | float             |
| float64        | double        | float             |
| string         | std::string   | str bytes         |
| time           | ros::Time     | rospy.Time        |
| duration       | ros::Duration | rospy.Duration    |

### 1.9.1.1 修改package.xml

在package.xml中添加如下代码，注意添加的位置，放在<export>之前。

```text
  <build_depend>message_generation</build_depend>
  <exec_depend>message_runtime</exec_depend>
```

### **1.9.1.2 修改CMakeLists.txt**

在find_package中添加message_generation

```text
find_package(catkin REQUIRED COMPONENTS
   roscpp
   rospy
   std_msgs
   message_generation
)
```

取消add_message_files的注释，并把刚刚定义的消息文件添加进去

```text
add_message_files(
    FILES
    Person_alone.msg
)
```

取消generate_messages的注释

```text
generate_messages(
    DEPENDENCIES
    std_msgs
)
```

在catkin_package中添加CATKIN_DEPENDS message_runtime

```text
catkin_package(
#  INCLUDE_DIRS include
#  LIBRARIES beginner_tutorials
    CATKIN_DEPENDS roscpp rospy std_msgs message_runtime
#  DEPENDS system_lib
)   
```

完成以上工作后，编译整个工作空间

```text
cd ~/test_ws
catkin_make
```

在终端中键入

```text
rosmsg show my_msg_srv/Person_alone
```

回车后，显示如下

```text
string name
uint8 age
```

证明自定义msg成功。

### **1.9.2 自定义服务消息srv**

首先创建一个srv文件夹

```text
roscd my_msg_srv
mkdir srv
cd srv
```

再创建一个AddTwoInts_alone.srv

```text
touch AddTwoInts_alone.srv
```

需要注意，定义消息类型时，名称尽量首字母大写。

直接双击打开，需要注意的是在srv中采用--来分隔请求数据和响应数据，即A、B是客户端发送的数据，而Sum是服务端在接收到请求后返回的数据。

```text
int64 A
int64 B
---
int64 Sum
```

srv中的类型格式也是ROS独有的，跟编程语言无关，这里仅做简单实例，更多的格式可以再具体了解。

同自定义msg一样，需要让ROS识别到自定义的srv，也需要对package.xml和CMakeLists.txt进行修改。

### **1.9.2.1 修改package.xml**

在package.xml中添加如下代码，注意添加的位置，放在<export>之前。（上一步自定义msg时已完成）

```text
  <build_depend>message_generation</build_depend>
  <exec_depend>message_runtime</exec_depend>
```

### **1.9.2.2 修改CMakeLists.txt**

在find_package中添加message_generation（已完成）

```text
find_package(catkin REQUIRED COMPONENTS
   roscpp
   rospy
   std_msgs
   message_generation
)
```

取消add_service_files的注释，并把刚刚定义的消息文件添加进去

```text
add_service_files(
    FILES
    AddTwoInts_alone.srv
)
```

在catkin_package中添加CATKIN_DEPENDS message_runtime（已完成）

```text
catkin_package(
#  INCLUDE_DIRS include
#  LIBRARIES beginner_tutorials
    CATKIN_DEPENDS roscpp rospy std_msgs message_runtime
#  DEPENDS system_lib
)
```

完成以上工作后，编译整个工作空间

```text
cd ~/test_ws
catkin_make
```

在终端中键入

```text
rossrv show my_msg_srv/AddTwoInts_alone
```

回车后，显示如下

```text
int64 A
int64 B
---
int64 Sum
​
```

证明自定义srv成功。

## **1.10 动手编写发布者节点（C++）**

1.8节我们自定义了一个Person_alone.msg，里面包含了姓名和年龄，让我们试着编写C++程序来实现这个消息的发布和订阅吧。

### **1.10.1 添加编译依赖**

在src文件夹下创建一个名为talker.cpp文件。

我们先不着急写代码，先去修改CMakeLists.txt。

首先在find_package中添加刚才自定义消息所在的功能包

```text
find_package(catkin REQUIRED COMPONENTS
        roscpp
        rospy
        std_msgs
        my_msg_srv
        )
```

取消add_executable的注释，并将第二个参数修改为cpp文件名

```text
add_executable(talker
        src/talker.cpp)
```

取消add_dependencies的注释

```text
add_dependencies(talker
    my_msg_srv_generate_messages_cpp)
```

这句代码是为了确保自定义消息my_msg_srv先编译，防止找不到头文件。

取消target_link_libraries的注释

```text
target_link_libraries(talker
    ${catkin_LIBRARIES}
)
```

注意到这三条语句的第一个参数都是talker，这个talker其实是真正的节点名称。也就是说我们刚才创建的cpp文件不管叫什么名字，只要我们在CMakeLists中将这三条语句的第一个参数都设为talker，那么编译完成后，就会生成一个名叫talker的节点。

注：将以上三条语句统一添加在最后也可以。

然后在package.xml中添加如下代码，注意添加的位置，放在之前。（上一步自定义msg时已完成）

```text
 <build_depend>my_msg_srv</build_depend>
```

### **1.10.2 发布者节点代码**

我们终于可以开始动手编写代码了。

```text
gedit ~/test_ws/src/beginner_tutorials/src/talker.cpp
```

```cpp
//引用ROS
#include <ros/ros.h>
//引用C++中的一些用法
#include <sstream>
//引用自定义的消息类型
#include "my_msg_srv/Person_alone.h"
//main函数传入的两个参数暂时不用管
int main(int argc, char **argv){
    //创建一个名为talker的节点 注意节点名称必须是唯一的
    ros::init(argc, argv, "talker");
    //创建节点句柄n 可以简单理解为一个节点的控制器 节点的一切操作都可以通过这个句柄完成
    ros::NodeHandle n;
    //创建一个publisher 消息类型为刚才自定义的my_msg_srv::Person_alone 发布到话题person 队列长度为1000
    ros::Publisher person_pub = n.advertise<my_msg_srv::Person_alone>("person", 1000);
    //设置发送频率 单位是Hz
    ros::Rate loop_rate(10);
    //开始循环发送
    int count = 0;
    while(ros::ok()){
        //创建自定义消息的类
        my_msg_srv::Person_alone Person_alone;
        //创建字符串流
        std::stringstream ss;
        //给ss赋值
        ss << "Zhang San ";
        //给要发送的消息赋值
        Person_alone.name = ss.str();
        Person_alone.age = count;
        //在终端显示发送的信息 便于观察
        ROS_INFO("%s", Person_alone.name.c_str());
        ROS_INFO("%d", Person_alone.age);
        //使用刚才创建的publisher把Person_alone发送出去
        person_pub.publish(Person_alone);
        //阻塞函数（一次） 用来处理节点订阅话题时的回调函数
        //该节点没有订阅任何消息 因此这里的spinOnce并非是必要的 但为了程序完整性默认加入该函数
        ros::spinOnce();
        //根据刚才设置的发送频率进行休眠
        loop_rate.sleep();
        ++count;
    }
    return 0;
}
```

编写完成后，来到工作空间目录下，打开终端进行编译

```text
cd ~/test_ws
catkin_make
```

编译正确完成后，就可以通过rosrun运行该节点了，别忘记启动roscore哦。如果忘记启动roscore也不要紧，talker节点会等待roscore启动。

```text
rosrun beginner_tutorials talker
```

回车后，终端窗口开始滚动显示信息，证明消息已经成功发送。

## **1.11 动手编写订阅者节点（C++）**

刚才我们编写了一个talker节点用来发来我们自定义的消息，现在我们再来编写一个订阅者节点用来接收talker节点发送的消息。

```text
gedit ~/test_ws/src/beginner_tutorials/src/listener.cpp
```

### **1.11.1 添加编译依赖**

在CMakeLists.txt最后添加如下代码

```text
add_executable(listener
        src/listener.cpp)
add_dependencies(listener
        my_msg_srv_generate_messages_cpp)
target_link_libraries(listener
        ${catkin_LIBRARIES}
        )
```

### **1.11.2 订阅者节点代码**

```cpp
//引用ROS
#include <ros/ros.h>
//引用自定义消息
#include "my_msg_srv/Person_alone.h"
//回调函数
void personCallback(const my_msg_srv::Person_alone::ConstPtr& person_alone){
    ROS_INFO("Hello [%s],age[%d]", person_alone->name.c_str(),person_alone->age);
}
//主函数
int main(int argc, char **argv){
    //创建一个名为listener的节点，注意节点名称必须是唯一的
    ros::init(argc, argv, "listener");
    //创建节点句柄
    ros::NodeHandle n;
    //创建一个subscriber 话题名称必须与刚才的发布者相同 队列长度为1000 第三个参数为回调函数
    ros::Subscriber person_sub = n.subscribe("person", 1000, personCallback);
    //阻塞函数
    ros::spin();
    return 0;
}
```

跟之前的发布者节点一样，写完之后编译，然后启动roscore和该节点。会发现节点启动了，但是窗口上并没有消息显示。这是因为我们没有启动发布者节点，没有消息发送给话题。因此，再启动刚才的talker节点，很快就能看见订阅者节点成功接收到了消息。

```text
rosrun beginner_tutorials listener
```

## 1.12 动手编写客户端节点（C++）

2.8节中我们自定义了一个服务消息，下面让我们通过代码实现这个这个消息的传递。先创建一个client.cpp文件。

### **1.12.1 添加编译依赖**

在CMakeLists.txt最后添加如下代码

```text
add_executable(client
        src/client.cpp)
add_dependencies(client
        my_msg_srv_generate_messages_cpp)
target_link_libraries(client
        ${catkin_LIBRARIES}
        )
```

### **1.12.2 客户端节点代码**

```cpp
//引用ROS
#include <ros/ros.h>
//可能是C标准库
#include <cstdlib>
//引用自定义服务类型
#include "my_msg_srv/AddTwoInts_alone.h"
int main(int argc, char **argv){
    //创建节点
    ros::init(argc, argv, "add_two_ints_client");
    if (argc != 3){
        ROS_INFO("usage: add_two_ints_client X Y");
        return 1;
    }
    //创建句柄
    ros::NodeHandle n;
    //创建客户端 消息类型为my_msg_srv::AddTwoInts_alone 请求的服务名称为add_two_ints
    ros::ServiceClient client = n.serviceClient<my_msg_srv::AddTwoInts_alone>("add_two_ints");
    //创建自定义服务消息的类
    my_msg_srv::AddTwoInts_alone TwoInts;
    TwoInts.request.A = atoll(argv[1]);
    TwoInts.request.B = atoll(argv[2]);
    //服务调用
    if (client.call(TwoInts)){
        ROS_INFO("Sum: %ld", (long int)TwoInts.response.Sum);
    }
    else{
        ROS_ERROR("Failed to call service add_two_ints");
        return 1;
    }
    return 0;
}
```

写完之后编译，通过rosrun运行一下，如果没报错就没问题。等我们写完服务端就可以验证客户端正确与否了。

## **1.13 动手编写服务端节点（C++）**

先创建一个server.cpp文件。

### **1.13.1 添加编译依赖**

在CMakeLists.txt中添加如下代码

```text
add_executable(server
        src/server.cpp)
add_dependencies(server
        my_msg_srv_generate_messages_cpp)
target_link_libraries(server
        ${catkin_LIBRARIES}
        )
```

### **1.13.2 服务端节点代码**

```cpp
//引用ROS
#include <ros/ros.h>
//引用自定义的服务消息
#include "my_msg_srv/AddTwoInts_alone.h"
//回调函数
bool add(my_msg_srv::AddTwoInts_aloneRequest  &req,
         my_msg_srv::AddTwoInts_aloneResponse &res){
    res.Sum = req.A + req.B;
    ROS_INFO("request: x=%ld, y=%ld", (long int)req.A, (long int)req.B);
    ROS_INFO("senging back response: [%ld]", (long int)res.Sum);
    return true;
}
//主函数
int main(int argc, char **argv){
    //创建一个节点
    ros::init(argc, argv, "add_two_ints_server");
    //创建节点句柄
    ros::NodeHandle n;
    //创建一个service 服务名称为add_two_ints 回调函数名为add
    ros::ServiceServer server = n.advertiseService("add_two_ints", add);
    ROS_INFO("Ready to add two ints");
    //阻塞函数
    ros::spin();
    return 0;
}
```

完成之后，编译工作空间。我们先不着急打开客户端检验，可以通过rqt工具箱来检验我们写的服务端是否正确。

先启动roscore和服务端节点，再键入

```text
rosrun rqt_service_caller rqt_service_caller 
```

系统会弹出一个图形化窗口，输入A、B的值，点击Call，如果服务端节点正确输出，则说明服务端节点没有问题。这时候再启动客户端节点

```text
rosrun beginner_tutorials client 1 2
```

服务端和客户端都正常输出结果3，说明我们编写的客户端和服务端节点都是正确的。

## **1.14 使用rosbag**

不难理解的一件事情是，我们在车辆上使用的激光雷达、摄像头等传感器，本质上就是为我们的处理器提供了各种各样的数据。也就是说，如果我们直接输入数据给处理器，其效果是一样的。这也就是rosbag的意义。

做一次试验会获得很多数据，通过rosbag我们可以把这些数据记录下来，之后可以利用这些数据我们就可以进行模拟。除此之外，当我们缺少某些硬件设施时，可以利用别人采集到的传感器数据来完成我们的试验。

现在让我们启动一只小海龟，同时启动键盘控制（到目前为止，启动小海龟的命令应该能够掌握）。

下面我们创建一个文件夹，用于存放本次学习中产生的bag文件。

```text
mkdir ~/bagfiles
cd ~/bagfiles
```

在bagfiles下开启一个新终端，键入

```text
rosbag record -a
```

回车之后，系统就开始记录小海龟的运动，回到键盘控制终端，随意移动小海龟几秒钟，然后回到运行rosbag的终端，按下ctrl+c退出。

现在关闭键盘控制节点，重新启动一只小海龟，在bagfiles文件夹下打开一个终端，键入以下命令文件名由时间戳决定，可以直接按TAB键补全

```text
rosbag play 2023-11-22-13-11-18.bag
```

可以发现小海龟会按照与刚才相同的轨迹运动。

## **1.15 使用python编程**

新建scripts文件夹

talker.py

```python
#! /usr/bin/env python
# -*-coding:utf-8-*
"""
    发布方:
        循环发送消息
"""
import rospy
from my_msg_srv.msg import Person_alone
if __name__ == "__main__":
    #1.初始化 ROS 节点
    rospy.init_node("talker")
    #2.创建发布者对象
    pub = rospy.Publisher("person",Person_alone,queue_size=10)
    #3.组织消息
    Person_alone = Person_alone()
    Person_alone.name = "Zhang San "
    count = 0
    #4.编写消息发布逻辑
    rate = rospy.Rate(1)
    while not rospy.is_shutdown():
        Person_alone.age=count
        pub.publish(Person_alone)  #发布消息
        rate.sleep()  #休眠
        rospy.loginfo("姓名:%s, 年龄:%d",Person_alone.name, Person_alone.age)
        count=count+1
```

listener.py

```python
#! /usr/bin/env python
# -*-coding:utf-8-*
"""
    订阅方:
        订阅消息
"""
import rospy
from my_msg_srv.msg import Person_alone

def personCallback(Person_alone):
    rospy.loginfo("接收到的人的信息:%s, age %d",Person_alone.name, Person_alone.age)


if __name__ == "__main__":
    #1.初始化节点
    rospy.init_node("listener_person_p")
    #2.创建订阅者对象
    sub = rospy.Subscriber("person",Person_alone,personCallback,queue_size=10)
    rospy.spin() #4.循环
```

client.py

```python
#! /usr/bin/env python
# -*-coding:utf-8-*
"""
    需求: 
        编写两个节点实现服务通信，客户端节点需要提交两个整数到服务器
        服务器需要解析客户端提交的数据，相加后，将结果响应回客户端，
        客户端再解析
    客户端实现:
        1.导包
        2.初始化 ROS 节点
        3.创建请求对象
        4.发送请求
        5.接收并处理响应

"""
#1.导包
import rospy
from my_msg_srv.srv import *
import sys
import logging
logging.basicConfig()
if __name__ == "__main__":

    if len(sys.argv) != 3:
        rospy.logerr("请正确提交参数")
        sys.exit(1)


    # 2.初始化 ROS 节点
    rospy.init_node("add_two_ints_client")
    # 3.创建请求对象
    client = rospy.ServiceProxy("add_two_ints",AddTwoInts_alone)
    client.wait_for_service()
    # 4.发送请求,接收并处理响应
    req = AddTwoInts_aloneRequest()

    req.A = int(sys.argv[1])
    req.B = int(sys.argv[2]) 

    resp = client.call(req)
    rospy.loginfo("Sum: :%d",resp.Sum)
```

server.py

```python
#! /usr/bin/env python
# -*-coding:utf-8-*
"""
    需求: 
        编写两个节点实现服务通信，客户端节点需要提交两个整数到服务器
        服务器需要解析客户端提交的数据，相加后，将结果响应回客户端，
        客户端再解析

    服务器端实现:
        1.导包
        2.初始化 ROS 节点
        3.创建服务对象
        4.回调函数处理请求并产生响应
        5.spin 函数
"""
# 1.导包
import rospy
from my_msg_srv.srv import *
# 回调函数的参数是请求对象，返回值是响应对象
def add(req):
    # 解析提交的数据
    sum = req.A + req.B
    rospy.loginfo("提交的数据:A = %d, B = %d, Sum = %d",req.A, req.B, sum)

    # 创建响应对象，赋值并返回
    resp = AddTwoInts_aloneResponse(sum)
    return resp


if __name__ == "__main__":
    # 2.初始化 ROS 节点
    rospy.init_node("add_two_ints_server")
    # 3.创建服务对象
    server = rospy.Service("add_two_ints",AddTwoInts_alone,add)
    # 4.回调函数处理请求并产生响应
    # 5.spin 函数
    rospy.spin()
```
在scripts目录下

```text
sudo chmod 777 *.py
```
