JBPM4.4共有18张数据表：
 

A。资源库和运行时表结构
JBPM4_DEPLOYMENT   流程定义表                                         
JBPM4_DEPLOYPROP 流程定义属性表                                     
JBPM4_EXECUTION  流程实例表  (主要是存放JBPM4的执行信息，Execution机制代 替了JBPM3的Token机制)

JBPM4_JOB  定时表(存放的是Timer 的定义)                                                                 
JBPM4_LOB  存储表 (流程定义相关的布署信息)                                                                  
JBPM4_PARTICIPATION 参与者表 (存放 Participation的信息，Participation的种类有Candidate、Client、Owner、 Replaced Assignee和Viewer。而具体的Participation既可以是单一用户，也可以是用户组。)

JBPM4_PROPERTY  引擎参数表
JBPM4_SWIMLANE  泳道表(Swim Lane是一种Runtime Process Role,多个Task可以一次分配到同一Actor身上。)

JBPM4_TASK 任务表  (存放需要人来完成的Activities，需要人来参与完成的Activity 被称为 Task).     

JBPM4_VARIABLE 上下文表  (存的是进行时的临时变量)

B。历史数据库表结构
JBPM4_HIST_ACTINST 流程活动(节点)实例表   (Activity Instance的历史记录)

JBPM4_HIST_DETAIL  流程历史详细表  (保存Variable的变更记录)

JBPM4_HIST_PROCINST 流程实例历史表   (Process Instance的历史记录)

JBPM4_HIST_TASK  任务历史表(Task的历史信息)

JBPM4_HIST_VAR  流程变量(上下文)历史表  (保存历史的变量 )

C。身份认证表结构  
JBPM4_ID_GROUP 组表

JBPM4_ID_MEMBERSHIP 用户角色表

JBPM4_ID_USER  用户表

 
--------------------- 
版权声明：本文为CSDN博主「鬼布」的原创文章，遵循CC 4.0 by-sa版权协议，转载请附上原文出处链接及本声明。
原文链接：https://blog.csdn.net/zhmi_1015/article/details/18810817