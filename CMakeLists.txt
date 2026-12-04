
cmake_minimum_required(VERSION 3.8)
project(potato_messages)

find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  #===メッセージを追加したらここに追記する===
  "msg/PotatoTest.msg"
  
  #===サービスを追加したらここに追記する===
  "srv/PotatoService.srv"
  
  #===アクションを追加したらここに追記する===
  "action/PotatoAction.action"
  
)

ament_export_dependencies(rosidl_default_runtime)

ament_package()
