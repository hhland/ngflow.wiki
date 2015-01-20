
# 第1章:总体说明
在本章中介绍了ccflow的产品信息、如何学好ccflow、ccflow可以满足什么样的应用环境、ccflow的开发模式、ccflow的演示环境、以及如何向ccflow提交代码。
1.0 致ccflow的使用者一封信
各位ccflow的爱好者、使用者、入门者：
    
欢迎您了解、认识使用ccflow，在您决心要使用软件ccflow之前您需要注意如下事项。
1，并非所有的爱好者都能成功的学习好、使用上ccflow。就算你开始抱有激情万丈的热情，也有粉身碎骨的可能，掌握好学习ccflow的方法很重要。
2，文档与视频是您学习好ccflow的法宝，ccflow的团队已经把所有您可能遇到的问题都写入了文档，所以您要付出充分的时间去学习与掌握这些文档，甚至背会这些ccflow总结出来的规则、技巧、技术。根据我们的实践证明，那些使用上ccflow的爱好者，在没有ccflow技术支持的帮助下没有一个不是看文档成功的。
3，没有学会应用之前，不要开始入门研究ccflow的代码，那样您会陷入牛角尖里，并且您看代码对您并没有多少的帮助，除非您已经熟练的掌握好了ccflow各个功能，了解了ccflow的设计原理与思想。
4，ccflow的设计思想与整体架构与国内外的很多同类的软件不同，不要拿别人的思想去套用ccflow，在您接触到其他的同类的软件后，在研究ccflow往往是一些思路思想与ccflow对应不上。
5，ccflow博大精深、完全掌握、游刃有余的使用ccflow非一月之功。你要有足够的耐心，反复的揣摩、试验、碰撞，你才能领会到ccflow设计的精华，你才会爱上ccflow，离不开ccflow。
6，一般来说ccflow的功能与ccflow的说明书是同步的，有时会出现发了功能但是没有修改说明书的情况，请耐心等待。
7，CCFlow 已经向社会承诺，核心代码100%的开源，并且永远开源，并不排除增值软件收费，如果你相信ccflow那就放心研究ccflow。
8，我们的技术支持是针对vip用户的，所谓的vip用户是付费向ccflow申请专业服务的单位，ccflow的发展基础是那些尊重知识产权、尊重作者劳动的vip用户的支持，如果您具有一定的条件请支持ccflow的发展，互利互惠。
9，为什么法律知识都明明白白的写入成册还要聘请律师？为什么医学知识都是敞开的为什么还要请医生看病？这是因为学业有专攻，那些书本描述的再详细也替代不了律师与医生的经验知识。同样也是如此，我们已经尽我们的可能把此操作手册写的详细也并不能保证您一定能够使用好ccflow，但是我们所做的所有努力都是帮助ccflow的爱好者们使用好ccflow。


致!!!                           CCFlow团队
济南驰骋信息技术有限公司


1.1:产品信息
产品名称: 驰骋.net工作流程引擎.
英文名称: chicheng workflow engine 简    称: CCFlow   版本: 5.0.0
开发历史: 2003-2013年. 性    质: 完全开源软件
许可协议: LGPL URL: http://www.gnu.org/licenses/lgpl.html
官方网站: http://ccflow.org
源 代 码: http://ccflow.org/Download.aspx 请用svn下载(地址可能有变化以官方网站为准).
运行环境: bs 结构. windows XP, windows server. win7 IIS6.0以上. .net4.0. Office2007 (如果需要单据打印.)
开发语言: VS2010. .net4.0 c#.net. 支持数据库: MSSQLSERVER, Oracle, Infomax, MySQL.
客 户 端: FireFox 3.0以上. IE6+,或者使用IE内核的浏览器.
引擎性能：请参考<< ccflow5效率测试报告.docx >>
组成部分: 流程图形设计器(有:cs版本与bs版本)/流程前台运行程序(BS结构)/流程服务(CS)/web的方式的表单设计器/BRP工具
基本功能: 图形化流程设计/智能表单web定义定义免程序开发/流程轨迹/单据自定义打印/邮件短信工作到达通知/自动任务分配/支持sdk模式开发/简洁集成/消息侦听/丰富事件接口/报表定义/工作量分析/绩效考核/手机访问
CCFlow: 懂管理就会开发基本流程, 会SQL就能达到中级开发水平解决复杂的逻辑问题与其它系统耦合,有编程基础就可以使用ccflow的sdk做高级的开发.
1.2:ccflow对使用者要求
CCFlow把使用者分为三种类型，流程基础设计人员、流程高级设计人员、流程二次开发人员，下面把不同层次的人员的知识要求与问题解决能力介绍如下。

流程基础设计人员：
知识要求：懂流程管理，流程业务知识，对信息化系统有一定的了解与掌握，能够做一些基础的维护。
流程处理能力：能够为单位建立基础的办公流程、业务流程。
说明：ccflow基本都是web界面化的操作，不需要编译、设计所见既所得。

流程高级设计人员：
知识要求：满足[流程技术设计人员]条件，会基础的SQL语法，能够编写函数，存储过程，具有一定的英文水平（因为ccflow物理表基本上按英文命名）。
流程处理能力：能够把ccflow与其它系统耦合起来工作，能够处理复杂的业务逻辑开发，能够有效的把ccflow与其它的业务系统耦合在一起。

流程二次开发人员：
知识要求：会写Javascript 脚本验证，具有一定的编程知识与能力。
流程处理能力：能够利用API可以与其它系统耦合起来工作，能够处理复杂的业务逻辑开发，能够有效的把ccflow与其它的业务系统耦合在一起。
1.3:如何学习好ccflow ？

1.3.1:快速的了解ccflow
在您下载ccflow之后你就会看到如下目录，此目录里面的文件是您快速了解ccflow助手。


你可以访问ccflow的博客，官方网站上有 http://ccflow.org 通过视频文件掌握ccflow的设计步骤与方法。

可以通过查看ccflow的图片，来掌握好ccflow.


1.3.2:学习ccflow步骤
   1, 加入CCFlow  qq技术交流群, 在官方网站上有。
2, 看完所有的视频文件, http://bbs.ccflow.org ，找到视频连接。
3,仔细的阅读 CCFlow发布的两个重要操作手册 它在 D:\ccflow\doc 这两个文档里系统的介绍了ccflow各个功能。
4,安装上CCFlow经典流程与表单演示学习环境, 把流程都调试走通，比着这些流程重新建一变。
5,及时关注 http://bbs.ccflow.org 上的更新，有问题及时反馈到bbs上。
6,研究开源软件您需要付出耐心。
1.4:CCFlow能够满足什么样的应用场景(完善中)？
我们经常接到客户的咨询电话，经常反应说我们的应用场景很特别，业务需求很复杂，ccflow是否可以满足我们的需要心理没有底。有的还说：“如果能够满足我家的需求，以后就可以‘横’着走路了。” ……..
CCFlow能够满足什么样的应用环境，在本章节中有详细的介绍，可以肯定的给你说你所遇到的应用ccflow基本都可以满足，不要总以为自己的应用场景比别人的特别。
以下的应用场景你是属于那种用户类型？可以对号入座。
1.4.1:场景1
描述：
我是一家软件公司，我公司的产品(或项目)是BS(或者CS)开发的，这个系统如下特点：

1，这个系统已经在客户那里运行了n年，有一定的数据基础，这些数据需要保留完整。
2，组织结构与权限控制已经足够完善。
3，表单与操作行为都已经得到市场或者用户的认可。
4，开发语言为java 或者其他。

现在应用系统中缺少工作流引擎支持业务发展，自己开发工作流引擎难度大、周期长我可以引入ccflow吗？

答复：
可以，现在分为如下两种方式，第一该系统中已经有
1.4.2:场景2 
描述：

我是一家xx业工厂的信息化主管，经常面对一些个性化的应用需要开发，各个业务部门无穷尽的提出各种各样的需求，但是手下的开发人员水平平，我需要的是一个流程开发平台，能够快速的帮助我完成各个业务部门的应用需求，让我的开发人员为每个业务部门可以定制工作流程，ccflow可以满足我吗？
答复：


1.4.3:场景3
描述：

我是一家小单位，我单位如下特点：
1，我单位没有信息化基础，没有专业开发人员。
2，单位制度健全，内部管理井井有条，领导支持并重视信息化建设。
3，我仅仅具备基础的计算机知识，实施过OA。
我可以使用ccflow吗？
 
答复：
可以，这样的情况可以考虑使用ccoa,ccim,ccflow,ccgpm , 可以使用BPM模式的ccflow，只要你足够有耐心钻研他。
1.4.4:场景4
描述：


答复：

1.5:概要说明
Ccflow设计器


CCFlow流程设计器概要说明：
CCFlow流程设计器上由silverlight4.0开发。
流程设计器集成了ccflow自由表单设计器、傻瓜表单设计器，关于这两类的设计器说明请参考表单设计器说明手册。
Ccflow流程设计器支持线形流程、父子流程、同表单分合流、异表单分合流程。足能够满足您们的业务流程应用模式。
CCFlow流程设计器全部实现了可视化设计，设计所见既所得。
CCFlow流程设计器可以导出xml 备份文件。
CCFlow方便调试，流程运行前体检，方便检查流程设计的错误。
CCFlow流程设计器概念少，名词简单通俗，好理解，上手快。
CCFlow支持报表定义。
1.6:流程的分类
CCFlow把流程分为公文类流程与业务类流程。
公文流程是以文档传递为基础的流程，而业务流程则是以表单数据为基础的流程。
表单区别:
公文流程的表单字段是固定的，一般不做变化，比如：文号，发文单位，收文单位，机密程度，紧急程度等等，而业务类流程表单是变化的。公文流程节点上只有一个表单，而业务流程有多个表单。
载体区别：
公文以文档为中心，公文流程表单是描述文档的属性，公文流程用户操作的前台表现形式以word 为处理工作的载体，采用了vsto技术，处理文件流转。
业务流程以IE或者cs程序为载体处理数据流转。
数据存储区别：
公文流程的数据分为三部分，流程运转记录存储在数据表里，公文模板存储在ftp服务器上，公文文档数据存储在ftp服务器上。

在本说明书中如果特别说明都是业务流程开发。
1.7:开发模式说明
CCFlow分为如下几种开发模式，您可以根据自己的需要选择合适自己的开发模式。
1.7.1:独立运行模式
与其它的系统不耦合，登陆与功能操作完全独立。


1.7.2:嵌入运行模式
Ccflow的功能都是以页面体现的，您可以根据本文章中的功能调用列表处理。
我们知道我们所做的应用程序都有三部分组成，标题区、菜单区、工作区。
CCFlow有重要的几个功能界面，发起、待办、在途、查询。这些功能都是一个个的小界面，把这些界面嵌入到您的应用程序工作区就可以了。

运行模式:

在应用人员看来，ccflow与您的系统是一个整体的项目，实际上他是有两个application提供服务的。
1.7.3:SDK开发模式
把整个环境融入到您的解决方案里面，采取调用静态的接口方法的方式处理。
比如：登陆，发送，撤消，删除，保存，转发。如何使用sdk模式开发流程，请参考本书的后面章节部分。
    CCFlow在演示环境中为各位准备了一个SDK表单模式的开发， SDK表单位于
D:\ccflow\trunk\CCFlow\SDKFlowDemo\QingJia

1.8:CCFlow自带的演示环境
对于自带的演示环境在本文章中第7章有详细的说明。
1.8.1:演示的组织结构
No	Name	密码 	部门	部门名称	岗位	岗位名称
zhoupeng	周朋	pub	01	总经理室	01	总经理
zhoushengyu	周升雨	pub	0101	市场部	07	销售人员岗
zhanghaicheng	张海成	pub	0101	市场部	02	市场部经理
zhangyifan	张一帆	pub	0101	市场部	07	销售人员岗
zhoutianjiao	周天娇	pub	0102	流程引擎研发部	08	程序员岗
qifenglin	祁凤林	pub	0103	技术服务部	04	技术服务部经理
fuhui	福惠	pub	0103	技术服务部	09	技术支持工程师
guobaogeng	郭宝庚	pub	0104	财务部	10	出纳岗
yangyilei	杨依雷	pub	0104	财务部	05	财务部经理
liping	李萍	pub	0105	人力资源部	06	人力资源部经理
liyan	李言	pub	0105	人力资源部	11	人力资源助理岗
						

1.8.2:流程&表单列表
 
1.9:关于CC论坛积分制度
建立积分制度的目的：
1，让会员积极回答别人的问题。
2，让会员积极共享自己的设计经验心得。
3，让会员积极分享自己的设计成果。
如何注册CC论坛会员?
   在论坛的显要位置，或者二级菜单里面有注册邀请连接，必须填写真是的内容才能注册。也可以向群里的朋友要邀请码。
如何获得积分？
1. 积极回答别人的问题.
2, 邀请有效的用户数.
   在您注册成功后点邀请主栏目上的[邀请您的朋友]，并生成一个url连接.
   把此连接通过qq,msn,email发给您的朋友，他注册后您就可以获得积分。
3. 向ccflow反馈bug与提出修改升级建议.
4, 积极贡献自己的设计经验与设计心得.
5. 贡献自己的设计的流程模板.
6. 向ccflow提供案例.

有了积分我能做什么？
1，获得ccflow的物资奖励.
2, 获得专家的优先解决问题的权利.
3, 获得更多的流程模板的权利.
4, 获得重要的技术资料读取的权利.
5, 新功能优先通知与获取的权利。

1.10:常见问题
ask: 到哪里可以下载到最新版本的ccflow? 如何安装?
-------------------------------------------------------------------------------------
re:
如何下载: http://ccflow.org/download.aspx 
如何安装: 下载后请打开:  \ccflow\doc\ccflow5.许可声明.安装步骤.txt


ask: 我想了解ccflow的基础信息.
-------------------------------------------------------------------------------------
1, ccflow是国内最大的开源的.net 工作流引擎.
2, 在国内.net领域: ccflow拥有广泛的爱好者，与最多的研究群体与应用群体.
3, ccflow 在国内众多的开源软件中，是为数不多的盈利的开源软件厂商.
4, ccflow 发展与2003年，起源于税务行业、现在已经没有行业化的特征、在各个行业里都有广泛的应用。
5，ccflow 声明，核心组件永远开源，并且保留与合作单位开发的行业性或者特定性的应用收费的可能。
6，关于ccflow 应用案例: http://ccflow.org/Case.aspx


ask: 如何自学好ccflow? 需要多少时间才能自学成功
-------------------------------------------------------------------------------------
1, 学习ccflow有风险，并非所有的爱好者都能学会。
2，如果你付出耐心，您一定学习好ccflow, 如果您的基础不错，也要准备一个月。
3，ccflow 魅力无穷，不要指望全部功能都要学会,记住所有的功能,了解用途,在使用时间去查手册.
4，耐心的把ccflow的两个重要文档看完  《驰骋工作流引擎-表单设计器操作手册.docx》 与 《驰骋工作流引擎-流程设计器操作手册.docx》 .
   然后看示例代码, 单元测试代码。


ask: ccflow 是不是完全开源的？官方的版本是不是最新的？
-------------------------------------------------------------------------------------
RE: 
1, 100% 的开放.
2, 发布的版本是最新的，并且是开发版本.
3, ccflow与ccform 的操作手册都是最新的并且公开的，都在svn里面？
4, ccflow 的讲义仅对c级用户开放, 如何成为c级用户请参考 http://ccflow.org/Voide.aspx


ask: ccflow5 开发完善了吗？有哪些功能是完善的？
-------------------------------------------------------------------------------------
1, ccflow5的 sdk 部分已经完成了, 每个功能基本对应一个单元测试。
2, ccflow5内部的功能界面引擎测试通过。
3, 对流程查询与报表部分，没有经过严格测试。
4, 网站上与系统提供的demo,部分流程有问题。
5, 对ie 以外的浏览器，没有严格测试.

ask: ccflow是基于 ms WWF 的吗？
-------------------------------------------------------------------------------------
RE: 
1，ccflow 没有基于 wwf 开发.
2. ccflow 的概念与理论体系是相对简单并且容易理解，容易配置.
3, ccflow 入门简单,面向业务人员与系统维护人员。
4，ccflow 提供api为开发人员提供高级开发接口。


ask: ccflow如何与我的系统集成？方便吗？
-------------------------------------------------------------------------------------
RE: 请参考流程引擎操作说明书.

ask: 我可以免费的使用ccflow吗？什么是lgpl开源协议？
-------------------------------------------------------------------------------------
re: 在遵守lgpl开源协议的情况下可以。

LGPL 开源授权协议概要:

1.如果您不对 ccflow 程序代码进行任何修改，直接调用组件，可以以任意方式自由使用：开源、非开源、商业及非商业。

2.如果您对 ccflow 程序代码进行任何的修改或者衍生，涉及修改部分的额外代码和衍生的代码都必须采用 LGPL 协议开放源代码。

3.无论您对 ccflow 程序代码如何修改，都必须在明显和恰当的位置宣告版权声明。 

 LGPL 开源授权协议全文：
  中文版:  http://ccflow.org/lgpl_ch.htm
  英文版:  http://ccflow.org/lgpl_cn.htm


ask: ccflow 如何收费? ccflow的商业模式是什么?
-------------------------------------------------------------------------------------
re: 您可以采取如下方式与ccflow合作.

1, 代码与应用级培训：
   1.1 ccflow提供一个周的远程或者现场技术培训+一年的远程技术服务,最低报价: 7万元。
   1.2 在技术服务一年里，优先解决vip用户提出的bug, 有义务解决vip用户提出的通用功能开发.
   1.3 ccflow 的培训不限制客户的参与的培训人数(可以邀请多个单位与您一起负担培训费用).
 

2, 购买商业软件授权.
   2.1 ccflow 为您签署商业授权说明书, 您可以自由的修改ccflow 包括ICON.  
   2.2 按项目授权: 授权费用以您与客户签订的合同的软件部分的 9% 收取授权费用(可以商议)。
   2.3 按产品授权: 授权费用以一年的销售收入 12% 收取授权费用(可以商议)。

3, 共同开发 让ccflow一起与您负担开发风险.
   3.1 对于重大项目，无法估计在发展过程中需要ccflow提供什么样的帮助，可以让ccflow与您一起负担开发风险. 同舟共济，共同完成项目开发。
   3.2 如果您已经识别到了可开发的内容，可以与ccflow 签署二次功能开发合同。
   3.3 这种方式合作，价格面议.

4, 整体项目外包.
   4.1 可以把您的整体项目外包给我们.
   4.2 商务由你们协调, ccflow 负责开发与实施.
   4.3 这种方式合作，价格面议.

ask: 我不知道ccflow是否适合我单位使用，我确认要采取付费的方式使用ccflow 想得到ccflow的快速帮助，如何办？
-------------------------------------------------------------------------------------
re: 那就向ccflow 的工作人员申请评估, 申请评估请仔细阅读ccflow的申请评估协议。
    首先需要填写一个申请评估申请单  http://ccflow.org/ccs/PG.aspx


ask: 我是一个小公司出不起7w,并且还想使用ccflow如何办？
-------------------------------------------------------------------------------------
1, 您可以邀请其他的公司一起与您负担培训费用，也就是组团培训.
2, 您可以与ccflow 一起签订合同共同负担开发风险。
1.11:如何向ccflow提交代码？
Ccflow是开源的工作流引擎，ccflow具有广阔的胸怀容纳来自各方，各个行业的爱好者，ccflow的丰富与发展离不开ccflow的爱好者的测试，修改。
在您使用ccflow时，如果需要修改bug，或者增加新的功能而修改ccflow的代码并且没有得到ccflow的书面授权。按照ccflow的lgpl开源协议，您必须把修改后的代码提交给ccflow，否则视为违反ccflow的协议，ccflow将有权利追究您的法律责任。
提交代码是您尊重ccflow的研发者劳动，并且遵守开源协议，以及尊重开源软件奉献共享的精神，同时也是ccflow 生生不息的保障。
如何把自己修改的代码如何向ccflow提交？是不是所有提交给ccflow的代码ccflow都要去接受？如何来保障每个爱好者提交的代码是严谨的健康的？在本章中我们会做出详尽的解答。
第一：并非所有增加的功能我们都需要接受。
这是因为在您的实际应用中，您所增加的代码，是为了满足你的行业应用，满足你的个性化需求，是为了方便与您的系统交互的个性化封装，这些抽象程度不高，应用范围窄，不具有通用性，所以这些将不会被采纳。
第二：什么样的代码才会被接受？符合如下标准。
1，您提出增加的功能是通用性的，是抽象程度相对较高的需求。
2，你的编码遵守了ccflow的编码规范，具备详尽的注释。
3，你的编码已经通过了现有ccflow单元测试，或者自己增加了单元测试。
4，具备严谨的设计文档，与操作说明书。

第三：如何提交我的代码？
如果你的代码符合了第二项标准，您可以把文档，代码发到bbs上，我们会把审核的结果通知给您，欢迎您提交优质的需求与代码。

1.12:用铁路局来比喻ccflow.
用铁路局来比喻流程管理系统,工作流引擎,表单.
我们把流程比喻成一个铁路系统，铁路局的结构设置就是ccflow的组织机构，这个组织结构是分级别的，铁道部、各个铁路局，分局。有明细的工作岗位、工作人员。大多工作人员一个一岗位、一人一部门。也有一个多部门一个多岗位的情况。这就是流程运行的组织结构基础，部门、人员、岗位。
   铁路局首先要做全局的规划，根据国内对货物旅客的运输要求做一个流程设计方案（ccflow的上线调研），根据需要调整与设置相关的岗位(组织结构的确立)。
比如有一批货物要从北京到济南到上海，这就要设计三个站点（流程设计）。
首先要建立站点，都要设置站点（类于流程的节点），火车运行的目的就是拉货物（类于数据传输）， 货物的载体就是车厢（类于表单）。
一列火车必须有一个火车头，这个火车头里有发动机人员驾驶，我们称呼为（系统车厢吧，类于ccflow的节点表单），它可以挂接多个车厢（类于ccflow的流程表单），这些车厢不被使用时它们放在车库里（类于ccflow的表单库）。
火车司机根据运输货物的性质不同（有的是货物，有的是旅客），来决定不同的行车方案，这就是ccflow的流程类型（普通类的、项目管理类的）。
火车在运行时要向外部发送信号，比如离站、到站。火车运行的状态不同的人员关心的内容不同。这些信息可按一定的规则发出来（类于ccflow的消息侦听）。
火车中途可以停止（流程暂停），因为其它问题可以需要倒车（流程的退回），根据不同的情况可以绕道与转向行使（流程的方向条件），需要时可以鸣喇叭（消息发送），可以换司机（工作移交）。火车司机需要经常向领导汇报火车运行情况（工作抄送），因为火车故障需要紧急停车（流程暂停），特殊情况需要撤消本次运输任务（流程撤消或删除）。
对于不同的铁路局的人员对列车(流程)的运行有不同的需求，领导需要查看不同的列车运行情况，正在运行(在途工作)与历史运行的(流程的历史数据)，对于铁路服务人员，我关心的是我服务过的，以方便我的工作考核。
做为铁路局的领导，他要经常考虑合理的合理的人员配置问题，他的参考依据就是历史运行的数据。他为了提高每个岗位的运行效率，要设置不同的时限要求。这就是流程的分析与流程优化。
第2章:CCFlow的安装
本章节中涉及到详细的ccflow下载、文件清单、详细的安装步骤、与您的系统集成、系统环境配置、如何集成到gpm，如何与ccim即使通讯连接。
2.1:下载ccflow
1, 请下载并安装svn软件，您可以在网络上搜索或者在ccflow官方网站上，加入qq群，在文件共享里可以下载svn。
2, 重启机器。
3, 打开资源管理器，转到d:根目录，点右键。
4, 找到svn checkout 菜单. 中文名词叫 检出。
5, 输入:下载地址，在官方网站上http://ccflow.org/Download.aspx  检出地址为: D:\CCFlow其它的选项目就不要变化。
6, 点确定按钮。

 注意svn 地址会有变化，请以官方网站为准。 http://ccflow.org/Download.aspx

7, CCFlow里面的文档与源程序，视频文件估计有140m，经常听到网友反映下载有问题您需要换一个网络环境。因为此服务器在国外，经常有dns的问题。
2.2:源代码文件清单
通过上述步骤把原来代码下载下来后，您就可以得到如下目录，仔细阅读每个目录存放的文件。
2.2.1:源代码截屏

如果您的机器上安装了vs2010 ，直接打开ccflow5.sln 文件，就可以得到完整的解决方案。
注意：如果您打开后一些解决方案文件没有被正确加载，有可能你的vs2010没有安装相应的插件，请打开 \tools目录，把他们安装起来。
打开后的应用程序:

2.2.2:基本目录 D:\ccflow\ trunk

D:\ccflow\DLL  -- 第三方组件中需要调用dll.
D:\ccflow\doc - 文档
D:\ccflow\trunk\CCFlow - -bs工作流程引擎前台.  
D:\ccflow\trunk\CCFlowServices - 流程服务程序.
D:\ccflow\trunk\CCFlowWebDesigner - silverlight流程设计器.
D:\ccflow\ trunk \CCFlowWord2007 - VSTO公文流程.
D:\ccflow\trunk \ExpandingApplication 行业应用通用代码。
D:\ccflow\ trunk \ CCFormDesigner 表单设计器。
D:\ccflow\ trunk \ WorkFlowTrack流程轨迹。
D:\ccflow\Tools 工具

2.2.3:组件层- Components目录结构
目录名	说明
D:\ccflow\trunk\Components\	组件目录.
D:\ccflow\trunk\Components\BP.En30	底层基类，它位于最低层，担负着与数据库交互，实体基类。
D:\ccflow\trunk\Components\BP.WF	工作流程引擎层
D:\ccflow\trunk\Components\BitmapCutter.Core	图片上传附件中，用于剪切图片的工具(引用开源组件)
D:\ccflow\trunk\Components\BP.SL	Silverlight公共类库
D:\ccflow\trunk\Components\BPPaint	手写板控件(引用开源组件，并在此基础上做了修改)

继承关系视图



2.2.4:前台应用程序目录结构. D:\ccflow\trunk\CCFlow\
目录名	说明
D:\ccflow\trunk\CCFlow\WF\Comm	通用功能层.

D:\ccflow\trunk\CCFlow\WF\Data	应用程序数据目录. 包含一些xml,等等。
D:\ccflow\trunk\CCFlow\WF\Data\Install	与安装有关系的文件

D:\ccflow\trunk\CCFlow\WF\Data\JSLib	系统javascript 函数库
D:\ccflow\trunk\CCFlow\WF\Data\Language	语言包(完善中)
D:\ccflow\trunk\CCFlow\WF\Data\Node	  cs流程设计器节点类型（cs流程设计器不在发展）

D:\ccflow\trunk\CCFlow\WF\Data\XML	xml配置文件不仅仅ccflow使用,bp框架也使用它。
D:\ccflow\trunk\CCFlow\WF\DataUser	用户数据目录
D:\ccflow\trunk\CCFlow\DataUser\Bill	单据打印生成数据
D:\ccflow\trunk\CCFlow\DataUser\CyclostyleFile	单据模板数据
D:\ccflow\trunk\CCFlow\DataUser\DtlTemplete	导入从表模板文件
D:\ccflow\trunk\CCFlow\DataUser\EmailTemplete	自定义邮件发送格式文件
D:\ccflow\trunk\CCFlow\DataUser\JSLib	用户自定义函数库
D:\ccflow\trunk\CCFlow\DataUser\JSLibData	用户自定义函数生成文件
D:\ccflow\trunk\CCFlow\DataUser\Log	系统日志文件
D:\ccflow\trunk\CCFlow\DataUser\ReturnLog	退回日志文件
D:\ccflow\trunk\CCFlow\DataUser\Siganture	签名文件
D:\ccflow\trunk\CCFlow\DataUser\Style	用户自定义风格文件。

D:\ccflow\trunk\CCFlow\DataUser\UploadFile	表单附件上传文件，单附件，与多附件。
D:\ccflow\trunk\CCFlow\DataUser\XML	用户系统配置文件
D:\ccflow\trunk\CCFlow\WF\DocFlow	公文流程(目前还不是很完善)
D:\ccflow\trunk\CCFlow\SDKFlowDemo	sdk开发模式的案例
D:\ccflow\trunk\CCFlow\WF\WAP	手机访问前台代码目录. (说明:对C级用户有效)
D:\ccflow\trunk\CCFlow\WF	ccflow前台应用程序层(主要的功能都是在这个目录里面)
D:\ccflow\trunk\CCFlow\WF\Admin	对ccflow的管理比如设计方向条件.报表定义
D:\ccflow\trunk\CCFlow\WF\MapDef	表单定义
D:\ccflow\trunk\CCFlow\WF\Rpt	报表展示
D:\ccflow\trunk\CCFlow\ClientBin	silverlight 程序.。
CCFlowDesigner.xap流程设计器，CCForm.xap表单设计器，Track.xap轨迹。
D:\ccflow\trunk\CCFlow\ SDKFlowDemo	sdk模式开发的一些案例？
.


2.2.5:单元测试目录结构 D:\ccflow\trunk\DemoAndTesting
说明：该目录存放单元测试与演示程序类库，单元测试是为了保障ccflow可以正确的运行，demo类库是用来让您入门ccflow的演示程序。这些目录在您使用ccflow时可以排除在外的。

目录名	说明
D:\ccflow\trunk\DemoAndTesting	单元测试主目录
D:\ccflow\trunk\DemoAndTesting\BP.Demo	Demo类库，用与演示与使用ccflow的demo应用程序而设计的类库。
D:\ccflow\trunk\DemoAndTesting\BP.TestCase	单元测试案例类库
D:\ccflow\trunk\DemoAndTesting\TestingApp	单元测试启动应用程序

2.3:软件运行环境要求
软件环境要求:
Window 系列， IIS6.0以上.   .net4.0 .   silverlight4.0以上. 
可选数据库: Oracle(各种版本), sqlsever(各种版本),MySQL(各种版本) ,Informax(各种版本)

2.4:独立运行模式与嵌入运行模式的概念与区别.
    在ccflow5的2013年8月以后发布的版本中，CCFlow区分了独立运行模式于嵌入运行模式，现把两种区别于相关的内容发布如下.

   1, 什么是嵌入运行模式?
      嵌入运新模式也称为ccflow的集成运行模式,比如我已经有了一个OA, CRM,EPR ， 我缺少工作流引擎这个部分，需要把ccflow嵌入到我的系统, 需要让CCFlow识别我的被集成系统
      这样的模式称为嵌入模式的开发. 这种模式的运行原理是：
       1， CCFlow使用精简的组织结构模式，仅仅需要 
           Port_Emp, 人员
           Port_Dept, 部门
           Port_Station, 岗位
           Port_EmpDept, 人员部门
           Port_EmpStation  人员岗位。
          五大表，这五大表表结构十分简单一共11个字段.
       2,  CCFlow删除这5大表，创建相同结构的视图，视图数据从被集成的系统影射。
      嵌入工作模式下的组织结构模式单一，权限的控制都是由被集成的系统所确定。

   2，什么是独立运行的模式？
      独立运行模式容易理解，他不依赖于任何系统，独立运行ccflow. 
      独立运行模式所涉及的组织结构相对复杂， 支持一人多岗位，多部门，支持职务，职务级别概念，涉及到组织结构存储的信息表如下。
      Port_Emp 人员
      Port_DeptType 部门类型
      Port_Dept 部门
      Port_DeptDuty 部门职务对应
      Port_DeptStation 部门岗位对应.
      Port_StationType 岗位类型
      Port_Station 岗位
      Port_Duty 职务
      Port_DeptDuty 部门职务
      Port_DeptEmp 部门人员
      Port_DeptEmpStation 部门人员岗位。
      以上11个表完整的表达了，并支持了，绝大部分组织结构的关系信息。

   3，如何去设置这两种模式？
      ccflow默认为独立运行模式， 打开ccflow的 web.config 文件，您会看到appSetting 部分的如下节点信息。
     <!-- 组织机构模式 @0=嵌入模式@1=独立模式. -->
     <add key="OSModel" value="1" />

   4, 两种模式的切换.
      1，在您安装时，一旦确定模式，就不要轻易去切换， 首先要根据对ccflow的用途在去做模式的设置.
      2, 独立工作模式的信息包含了嵌入模式的数据信息，所以独立模式向嵌入模式转换不会出现问题。
      3，嵌入模式向独立模式转换需要手工的根据两者的结构与数据，进行转换，ccflow不提供自动转换工具.
2.5:如何让ccflow支持相对路径？为什么要支持相对路径？
把ccflow集成到您的应用系统，请参考以前的方案。 如果需要把ccflow的代码与目录移动到您所指定的目录里，比如 /Plug-in/CCFlow, 您就需要按照如下步骤执行。

1，把WF , DataUser，ZhiDu（如果需要）,AppDemo, AppDemoLigerUI , OrganizationalStructure.asmx 移动到 \Plug-in\CCFlow\*.* 下面。

2， 增加或者修改web.config 里面的信息.

	<!-- 配置信息路径--> 
     <add key="DataDirPath" value="Plug-in\CCFlow\WF" />
    <!--用户数据路径 -->  
    <add key="DataUserDirPath" value="Plug-in\CCFlow\" /> 
    <!-- 应用程序目录 -->
    <add key="CCFlowAppPath" value="/Plug-in/CCFlow/" />
2.6:独立运行安装步骤
如何安装并设置ccflow开发环境?
===================================================
  安装设置CCFLOW前，为了保证显示效果，请确认已经安装了 D:\ccflow\trunk\Tools 下面的iewebcontrols.msi及owc11.exe   office组件

  安装微软silverlight，目前微软银光的版本为4.0，可以从  http://www.microsoft.com/silverlight/   下载并安装 ,如果您本机上是4.0以下的版本请删除它在安装它。

2.6.1:步骤0, 确认升级到IE7 以上，并且做如下设置.
   1, 菜单->工具->Internet 选项-> 隐私 -> 把打开弹出窗口阻止程序 关闭上，否则一些功能就不能使用.

   2, 菜单->工具->Internet 选项-> 常规 -> 浏览历史记录设置-> 选中 () 每次访问此网页时. 单选按钮. 点确定，以避免缓存对程序有影响。 

   3, 确认您是以administrator 超级用户进行安装的。

2.6.2:步骤1，使用 svn下载源程序,请查看如下连接.
   http://svn.ccflow.org:88/svn/CCFlow UserName ccflowlover PassWord:ccflowlover
   如果您不会使用svn请看这里: http://hi.baidu.com/ccflow/blog/item/427ceff4ff96d03bbc3109b9.html


2.6.3:步骤2, 创建数据库.

    1, 建立数据库(不管您用的什么数据库,oracle,mysql,sqlserver系列),先创建一个空白的数据库名称为: ccflow5
    2, 请看下面第5步骤, 为数据库配置链接.
2.6.4:步骤3, 配置连接数据库
修改 D:\ccflow\trunk\CCFlow\web.config Appsetting 节点中的数据库连接。
    如下：【如果使用的是MSSQL数据库，修改数据库的链接的用户名和密码即可】
  <appSettings>
  <add key="IsDebug" value="0" />
  <add key="SysLanguage" value="CH" />
  <add key="SysNo" value="WF" />
  <add key="SysName" value="驰骋工作流" />
  <add key="InitConnNum" value="10" />
  <!-- 数据库连接url. -->
  <add key="AppCenterDSN" value="Password=123;Persist Security Info=True;User ID=sa;Initial Catalog=ccflow;Data Source=.;Timeout=2" />

  <!--CCFlow支持的数据库类型, MSSQL, Oracle, DB2, MySQL,InforMix  注意区分大小写. 还要检查此数据库用户是否具有足够的权限可以创建表、视图、存储过程、函数。 -->
  <add key="AppCenterDBType" value="MSSQL" />

2.6.5:步骤4, 建立网站应用:

   4.1, 开始->> 运行->> 输入 inetmgr 打开IIS管理器.

   4.2, 确认您的机器已经安装上了.net4.0, 并且，启用了它:

      For Win7用户: 把鼠标点在Internet信息服务(IIS)管理器的根节点，找到 IIS 分组中的 [IASPI 和CGI的限制] 图标，确认ASP.NET v4.0 相关的dll是否被允许.
      For Win2003用户: Internet 信息服务树上找到 Web服务扩展. 确认 ASP.NET v4.0.*** 是存在或者被允许?

      如果没有找到 ASP.NET v4.0 则是您没有安装.net4.0 Framework, 请下载安装解决.

   4.3, 建立网站, 网站名称为CCFlow5  主目录为: D:\ccflow\trunk\CCFlow, 应用程序池为 ASP.NET v4.0 Classic. (建议单独建立一个应用程序池.)


2.6.6:步骤5, 启动流程设计器
   BS版本流程设计器路径, Silverlight  版本. 
   http://localhost

   如果在打不开流程设计器，请参考下面的常见问题，会有多种情况导致设计器不能运行.

2.6.7:步骤6, 启动流程服务: 用来发短信与邮件的服务. 
a    D:\ccflow\trunk\CCFlowServices\bin\Release\CCFlowServices.exe 
    把他在桌面上创建一个快捷方式.
2.6.8:常见安装问题
更多信息请参考\ccflow\Documents\ccflow.许可声明.安装步骤.txt

1, 在internet 信息服务(iis) 中， web 服务扩展 asp.net v4.xxxxxx 的dll 没有被允许.

2, 没有注册 asp.net 到iis 上. 需要执行如下命令.
   cd C:\WINDOWS\Microsoft.NET\Framework\v4.0.30319   (32位)
   cd C:\WINDOWS\Microsoft.NET\Framework64\v4.0.30319 (64位)
   aspnet_regiis.exe -ua
   aspnet_regiis.exe -i

3, 没有配置mime 类型, 导致流程轨迹图,流程设计器不能被使用. 处理方法.

  windows XP 或 win2003 server 用户:
    打开IIS->站点属性->HTTP头->MIME类型->新建： 
  扩展名： .xap     MIME类型：  xapapplication/x-silverlight  
  扩展名： .xaml   MIME类型：  application/xaml+xml

  Win7 用户:
    1， 启用iis7.
        控制面板-> 程序和功能-> 在左边有打开或者关闭windows功能.
        把 Internet information services. 与 Internet 信息服务 全部选择上。
   
          
    2,  设置mime类型.
     
       开始->运行->输入inetmgr . 把鼠标放在根节点上, 选择iis 分组中的 MIME类型.

       扩展名： .xap     MIME类型：  xapapplication/x-silverlight  
       扩展名： .xaml   MIME类型：  application/xaml+xml


4. 出现用户名及密码错误，请在web.config 文件中.
    <identity impersonate="true" userName="administrator" password="123456"/>
   中的 impersonate="true" 修改成 impersonate="false" 或者填写正确的密码.

5. silverlight 版本不是 4.0以及4.0以上，请先卸了，重新安装。


6. 造成流程设计器不能正常打开的原因:
   1, 有可能是c:\windows\temp 目录访问权限有限制, 修改一下该目录的访问权限，比如everyone都可以读写试一下(不建议您这样)。

7, 在按下安装一步时，遇到创建表或者数据库的错误。
   1, 指定连接里面数据库用户没有权限，导致错误。
   2, web.config 中的 数据库类型设置错误.
       <add key="AppCenterDBType" value="MSSQL" />

8, 如果出现:
    C:\Windows\Microsoft.NET\Framework64\v4.0.30319\Temporary ASP.NET Files”的写访问权限。的错误提示.
 
   解决办法:
   把“IIS_IUSERS”和您自己的系统用户赋予它操作 C：\WINDOWS\TEMP文件夹的权利，重新启动IIS，并尝试再次运行Web应用程序。   9. 如果以上方式都不奏效.
   cd C:\WINDOWS\Microsoft.NET\Framework\v4.0.30319
   aspnet_regiis.exe -ua
   aspnet_regiis.exe -i
   
   重新安装，就有可能解决，此时可以寻求您的同事解决。

10, 如果sl工作正常，进入流程设计器的登录界面，但是admin登录不进去，提示错误。

    原因:有可能是: *.asmx 文件解析的方式不对，不是 Framework 4.0.

    处理方法: 在IIS的“处理程序映射”，添加脚本映射 *.asmx     %windir%\Microsoft.NET\Framework\v4.0.30319\aspnet_isapi.dll

2.7:与您的系统与ccFlow组织结构表耦合(集成)
2.8:如何实现与您的系统代码级的集成?
第一步：实现组织结构的集成。
第二步：把ccflow的四个重要的类库引入到您的解决方案里，它们分别是BP.En30,BP.WF,BP.WebContral,BP.OS
第三步：把d:\ccflow\truck\ccflow\ 下面的三个前台文件夹放入到您的web工程里。分别是WF,ClientBin,DataUser.
第四步：把ccflow的web.config的配置信息appsetting 中间的部分放入您的web.config里。

2.9:系统配置
2.9.1:WebConfig配置

详细的描述：D:\ccflow\trunk\CCFlow\Data\XML\ WebConfigDesc.xml。

<appSettings>
    <!-- CCIM的数据库位置通过调度系统把消息写入CCIM. 如果CCIM是与ccFlow集成，就配置ccflow所在的数据库名称,
    如果CCIM是与CCPort集成一配置CCPort连接的数据库. -->
    <add key="CCIMDBName" value="ccPort.dbo" />
    <!-- 流程控制按钮位置 @Top=头部@Bottom=底部 -->
    <add key="FlowCtrlBtnPos" value="Top" />
    <!-- 用户信息显示格式 @0=UserID,用户名@1=UserID@2=用户名 -->
    <add key="UserInfoShowModel" value="0" />
    <!-- 组织机构模式 @0=集成(嵌入)模式@1=独立运行(BPM)模式. -->
    <add key="OSModel" value="0" />
		<!-- 是否:debug状态. 0 表示不是, 1 是，如果系统发布后，请将此修改成0，以提高执行效率。 -->
		<add key="IsDebug" value="0" />
		<!-- 是否为流程增加一个优先级 -->
		<add key="IsEnablePRI" value="1" />
    <!-- 是否启用共享任务池 -->
    <add key="IsEnableTaskPool" value="1" />
		<!-- 是否启用草稿 -->
		<add key="IsEnableDraft" value="0" />
    <!-- 是否启用制度 -->
    <add key="IsEnableZhiDu" value="0" />
    <!-- 分页数据大小,每页显示的数量. -->
    <add key="PageSize" value="24" />
    <!-- 是否启用消息机制 -->
    <add key="IsEnableSysMessage" value="1" />
    <!-- 是否启用检查用户的状态 -->
		<add key="IsEnableCheckUseSta" value="0" />
		<!-- 是否启动工作时打开新窗口 0=在本窗口打开,1=在新窗口打开, 2=打开流程一户式窗口 -->
		<add key="IsWinOpenStartWork" value="1" />
		<!-- 是否打开待办工作时打开新窗口 -->
		<add key="IsWinOpenEmpWorks" value="1" />
		<!-- DataDirPath 系统配置文件路径 -->
		<add key="DataDirPath" value="WF" />
		<!-- 是否显示用户名与在轨迹节点里,默认为1. -->
		<add key="FlowDesignerIsShowUserNameInNode" value="1" />
		<!-- 是否启用开始与虚拟节点,默认为1. -->
		<add key="FlowDesignerIsEnableStartEndNode" value="1" />
    <!-- 服务器的URL,用于cs流程服务中获取url信息，来执行流程事件 -->
    <add key="BaseUrl" value="http://127.0.0.1/" />
    <!-- 是否是集团使用 -->
    <add key="IsUnit" value="0" />
    <!-- 富文本文件上传位置 -->
    <add key="RichTextBoxAttached" value="\\DataUser\\RichTextBoxAttached\\" />
    <!-- 流程人员设计岗: 如果不设置，就会认为只有admin可以设计流程 -->
    <add key="FlowDesignerStation" value="00" />

    <!-- 数据库连接配置:  AppCenterDBType类型为Oracle,MSSQL,Informix
         注意:
         1，数据库用户必须有一定的权限否则创建表会出错误.
         2，如果是Informix数据库请注意要首先执行一些sql脚本.
         3, 目前不支持MySQL.
     -->
    <add key="AppCenterDSN" value="Password=ccflow;Persist Security Info=True;User ID=sa;Initial Catalog=ccPort;Data Source=.;Timeout=10;MultipleActiveResultSets=true"/>
    <add key="AppCenterDBType" value="MSSQL"/>
      
		<!-- 数据库连接 Demo    
      <add key="AppCenterDSN" value="Host=10.0.2.36;Service=8001;Server=niosserver; Database=nios_flow3; UId=npmuser; Password=npmoptr2012;Database locale=en_US.819;Client Locale=en_US.CP1252"/>
      <add key="AppCenterDBType" value="Informix"/>
    
      <add key="AppCenterDSN" value="Data Source=localhost;Persist Security info=True;Initial Catalog=ccflow;User ID=root;Password=jiaozi;"/>
      <add key="AppCenterDBType" value="MySQL"/>
 
      <add key="AppCenterDSN" value="Password=ccflow;Persist Security Info=True;User ID=sa;Initial Catalog=tongwang;Data Source=.;Timeout=999;MultipleActiveResultSets=true"/>
      <add key="AppCenterDBType" value="MSSQL"/>
  
      <add key="AppCenterDSN" value="user id=ccflow;data source=orcl;password=ccflow;Max Pool Size=200"/>
      <add key="AppCenterDBType" value="Oracle"/>
       -->
    
		<!-- 发送邮件的设置，为流程服务设置的邮件发送。 -->
		<add key="SendEmailHost" value="smtp.gmail.com" />
		<add key="SendEmailPort" value="587" />
		<add key="SendEmailAddress" value="ccflow.cn@gmail.com" />
		<add key="SendEmailPass" value="ccflow123" />
    <!-- 是否启用ssl 加密? 有的邮件服务器不需要加密，就设置为0. -->
    <add key="SendEmailEnableSsl" value="1" />
    <!-- 默认语言 CH 为简体中文,其它语言请参考枚举 -->
		<add key="SysLanguage" value="CH" />
		<!-- 初始化的数据库缓存池数量根据自己的服务器性能，与访问者多少的需要,设置相应的参数,以提高并发访问效率. -->
		<add key="InitConnNum" value="10" />
		<!-- 系统编号:不要修改它. -->
		<add key="SysNo" value="CCFlow" />
		<add key="SysName" value="驰骋工作流程管理系统" />
		<!-- 客户编号:此编号用户处理不同的客户个性化的要求. -->
		<add key="CustomerNo" value="CCFlow" />
		<add key="CustomerName" value="驰骋软件" />
		<!-- 每次取最大数据行数(不要修改) -->
		<add key="TopNum" value="99999" />
		<!-- 默认每页数据行数(不要低于5) -->
		<add key="PageSize" value="15" />
		<!--群集IP: 对于群集有效 -->
		<add key="CIP" value="127.0.0.1" />
		<!--单据ftp服务器配置:如果没有用到就可以忽略掉. -->
		<add key="FtpIP" value="192.168.1.100" />
		<add key="FtpUser" value="administrator" />
		<add key="FtpPass" value="aaaa" />
		<!--有关考核信息设置:利用如下配置系统就可以获取每个节点的时效信息,可以把非工作时间排除在外. -->
		<add key="AMFrom" value="08:30" />
		<add key="AMTo" value="11:30" />
		<add key="PMFrom" value="13:00" />
		<add key="PMTo" value="17:30" />
		<!-- 周休息类型: 0双休,1单休,2不休-->
		<add key="WeekResetType" value="0" />
		<!-- 假期设置-->
		<add key="Holiday" value="10-01,10-02,10-03,10-04,10-05,05-01,05-02" />
		<!--服务信息: 当程序出现异常就会显示该信息,以方便通知管理员处理. -->
		<add key="ServiceMail" value="ccflow@ccflow.org" />
		<add key="ServiceTel" value="0531-82374939" />
		<!-- 是否显示标题图片:对独立运行模式有效.  -->
		<add key="IsShowTitle" value="1" />
		<!-- 是否显启用风格: -->
		<add key="IsEnableStyle" value="1" />
		<!--是否提示流程数量 -->
		<add key="IsShowFlowNum" value="1" />
		<!-- 是否显示用户编号:对于英文用户有效 -->
		<add key="ShowUserNoOnly" value="0" />
		<!--用来惟一标识用户，主要用来根据不同的用户显示不同的Logo-->
		<add key="CompanyID" value="CCFlow" />
		<!--FTP 相关的-->
		<add key="FTPServerIP" value="ftp://ccflow.org" />
		<!-- 在FTP上的惟一标识,最好换成公司或个人的英文名(只有ccflow的VIP客户才允许)-->
		<add key="UserIdentifier" value="CCFlow" />
	</appSettings>






2.9.2:PC访问主菜单配置
如下图：

文件位置：D:\ccflow\trunk\CCFlow\DataUser\XML
显示效果


2.9.3:移动设备访问主菜单配置
此部分将要被android 版本的ccflow代替。





2.10:把CCFlow集成到GPM
不建议新手研究GPM
2.10.1:什么是GPM？
GPM系统是cc向社会免费提供的开源的权限管理系统，它是cc家族产品与外部系统的桥梁，如果您的系统集成了GPM，那么您就可以与cc家族的其它产品都集成成功了。
CC家族产品都可以独立运行的。
关于更多的GPM系统信息请参考: 
D:\ccflow\CCPortal\CCGPM\Document\驰骋权限管理与单点登录系统-操作手册-CCGPM.doc
2.10.2:如何把ccflow集成到GPM？
如果您已经使用上了ccflow，请先bak您的数据库，然后组织结构表导入GPM里面去。
下面以SQLSERVER 为列来说明如何集成到GPM
USE ccflow
GO
DROP TABLE Port_Dept;
DROP TABLE Port_Station;
DROP TABLE Port_Emp;
DROP TABLE Port_EmpStation;
DROP TABLE Port_EmpDept;
/*
DROP VIEW Port_Dept;
DROP VIEW Port_Station;
DROP VIEW Port_Emp;
DROP VIEW Port_EmpStation;
DROP VIEW Port_EmpDept;
*/

GO
  
CREATE VIEW Port_Dept 
AS
SELECT * FROM GPM.dbo.Port_Dept
GO

CREATE VIEW Port_Station
AS
SELECT * FROM GPM.dbo.Port_Station
GO
CREATE VIEW Port_Emp 
AS
SELECT * FROM GPM.dbo.Port_Emp
GO
CREATE VIEW Port_EmpStation 
AS
SELECT * FROM GPM.dbo.Port_EmpStation
GO
CREATE VIEW Port_EmpDept 
AS
SELECT * FROM GPM.dbo.Port_EmpDept
GO 

2.11:把消息写入驰骋即时通讯CCIM
在ccflow运行过程中会产生很多的消息，比如：待办、退回、转发、流程侦听、抄送。这些消息需要通过一定的方式传(比如：邮件、短信、内部消息、移动设备、即时通讯)递给相关人同处理。
本章节介绍如何把ccflow的消息写入驰骋即时通讯CCIM。
步骤如下：
第一步：要把ccflow集成到GPM中，请参考上一章节。
第二步：启动流程服务，把写入CCIM的开关打开。


2.12:把我的程序代码与与ccflow的代码集成到一起
这里所说的深度集成，就是把您的应用程序代码与ccflow的应用程序代码高度的集成在一起。它包含了组织解构的集成与两个应用程序之间的代码集成，这种模式下，您可以调用ccflow的api随心所欲的处理您的业务逻辑。
你需要按照如下步骤执行深度的集成。
 
步骤1：把ccflow下载到d:\ccflow下。
步骤2：打开您的解决方案把四个类库加入您的解决方案里。


这些类库分别位于：
D:\ccflow\trunk\Components 与 D:\ccflow\CCPortal\CCGPM\Components 目录下。
步骤4：把d:\ccflow\Truck目录下的 如下文件夹copy到您的解决方案里.


步骤5： 把 D:\ccflow\trunk\CCFlow\web.config中的appsetting部分copy到您的web.config中。
步骤6： 修改数据库连接,我们建议把ccflow的数据库与您的应用程序数据库的配置设置成一个，执行应用程序安装,运行: WF\Admin\DBInstall.aspx 文件，注意这里不要选择安装demo了。
步骤7：把组织解构集成，就是删除ccflow的5个组织结构表，然后创建5个视图。
2.13:ccflow是如何升级？
CCFlow把更新分成三类, 应用程序代码更新、数据表结构更新、数据更新.
应用程序代码更新，不用说了直接用svn根据网站发布的获取地址去更新就可以了。
数据表结构更新、数据更新ccflow放在 /WF/Admin/XAP/Designer.aspx 的文件下面, 在您以升级的模式进入ccflow时，ccflow会执行升级代码进行更新。

我们会保持2年更新，就是说您两年以前使用ccflow, 一直没有更新，如果您下载了CCFlow新代码，ccflow会把2年内的补丁包都自动打上。

当您遇到问题时，请及时在bbs上反馈，如果收到更新的通知，请在更新代码后以升级的模式进入流程设计器。
其它：
1，ccflow有数据表自动修复功能，在您使用ccflow是有时间第一次看到一个错误，第二次就没有了，这是因为您没有用升级的模式登录ccflow, 在遇到新程序与旧的数据表结构不一致时，ccflow会自动修复上，第二次运行就没有错误了。
2，不要尝试每次都去更新，如果现阶段驰骋工作流引擎已经满足了您的需要，那就不要去更新。
3，如果您是在内网应用，需要下载的ccflow更新到您的内网上去，注意copy如下目录 。\WF  \ClientBin  \bin  \AppDemoLigerUI  \AppDemo




第5章:SDK模式的开发
5.1:Ccflow的组成部分
在研究ccflow的sdk开发模式之前我们首先研究ccflow的组成部分。
我们用一个图来标识组成部分：

Ccflow的后台组成部分：流程设计器+表单设计器+流程服务
流程设计器是定义流程：定义流程图、流程方向、流程条件、流程属性节点属性运动规则，定义表单与节点的关系，导入导出流程模版，对运行的流程干预（比如：流程删除、强制移交、强制终止、运行流程查询）。
表单设计器：定义表单的元素以及表单元素之间的业务规则，这部分由表单设计器手册单独描述。
流程服务：它是一个cs程序，用于启动定期的流程、执行自动发送的节点、执行发送邮件短信、执行把数据写入即时通讯系统。
Ccflow的前台组成部分：流程解析执行器+表单解析执行器
流程解析执行器：读取流程的定义信息、按照定义的规则执行流程的运转。
表单解析执行器：读取表单的定义信息，展现表单元素，解释并执行表单的业务逻辑，这部分由《驰骋表单设计器操作手册详细说明》

本书中主要介绍流程解析执行器
流程解析执行器=菜单+工作执行器+工作查看器
菜单：发起、待办、未完成、已完成、查询，这些菜单列表都可以通过ccflow的api获取一个数据集合datatable，然后呈现出来，这些功能呈现出来后，就要链接到工作处理器上或者工作查看器上。
工作处理器 = 工作控制按钮工具栏 + 表单。

工作查看器：用来查看流程运行的情况，可以查看已经完成与未完成的流程。

  

5.2:CCFlow的sdk模式开发概要介绍
Ccflow的所有的功能基本上都是调用ccflow的api来完成的。
菜单部分：获取发起流程列表、待办、在途、抄送。。。 这些菜单的形成是通过ccflow的api获得一个数据源然后把他们呈现出来。
在流程的操作过程中：流程的发送、退回、转发、移交、删除、撤销、加签也是通过一定的参数调用ccflow的api完成的。
这些api都存放在:BP.WF. Dev2Interface 里面。


5.3:从一个demo上了解sdk模式的ccflow开发
我们为用户准备了一个简单版本的demo， 从这个demo里面您可以看到发起、待办、在途、抄送、已完成5大功能的基本调用方法。


5.3.1:发起
说明：一个流程能被那些人发起是有该流程的开始节点的节点访问规则确定的，同样一个人能够发起的流程是有该人员的岗位权限部门权限决定的。
发起流程的api就是返回一个结果集合。
5.3.2:待办
5.3.3:未完成
5.3.4:已完成

5.4:SDK常用的方法




移动端或者第三方程序调用工作处理器接口:
发起工作调用格式:
http://yourserver/WF/Port.aspx?UserNo=zhoupeng&UserID=xxccccxx&DoWhat=Start&FK_Flow=001

待办调用格式: 
http://yourserver/WF/Port.aspx?UserNo=zhoupeng&UserID=xxccccxx&DoWhat=DealWork&FK_Flow=001&FK_Node=101&WorkID=232&FID=0&IsRead=1&Paras=xxxxx

说明： IsRead 与Paras 都是可以从数据源列表中获取到的。
      SID 是在登录后返回来的安全验证码。


工作查看器的调用方法：
在在途、已完成、未完成、抄送列表中需要调用工作处理器功能界面
格式如下:
http://yourserver/WF/Port.aspx?UserNo=zhoupeng&UserID=xxccccxx&DoWhat=OneWork&FK_Flow=001&WorkID=232

5.5:CCFlow提供的通用的组件
请打开如下目录查看：


审核组件




第6章:数据查询\统计\考核\报表
一条流程从发起，经历发起、运行、退出三个阶段，在流程运行过程中都要对流程数据进行查询统计与分析。
说明：此部分功能在升级过程中。
6.1:查询数据是如何产生的？
流程数据是流程运行的副产品，是在整个管理活动中最后的结果。我们知道所有的流程数据在流程运行的过程中，都会把数据copy到流程数据表即：NDxxRpt , (xx 为转化成int类型的流程编号)。 关于运行的表机制结构请参考第6章。
报表的查询也是基于这个表的进行设计与查询的。
6.2:查询列表字段筛选
用来移除或者添加查询要显示的列。

选择要显示字段，然后点保存按钮。
6.3:列表字段显示顺序
在执行查询字段筛选后，系统就会让您开始执行列的显示顺序，如下图。

移动方向箭头，就可以改变顺序 ，本功能没有保存按钮。
6.4:查询条件设计
查询条件，就是在查询与分析时的条件，凡是外键、枚举、Boolen类型的字段都可以做为查询条件，如果不设置系统默认为部门与年月，为查询条件。

选中字段，点保存按钮。
6.5:重设默认值
清除以上设计，恢复默认值。
恢复默认值后，查询条件为:部门与年月，查询列为流程的基本属性列（流程状态 标题 操作员部门 发起人 发起时间 参与人 跨度(天) 结束人 结束时间 年月 单据文号）。
6.6:数据展现的四大方式
Ccflow对流程运行的数据处理分为流程查询，统计分析，对比分析3大固定的通用的操作模式。
6.6.1:通用数据查询：
是对数据结果的查询，是通用的查询方式，有三大部分组成。查询条件，显示区域，翻页区域。
6.6.1.1:表格展现

6.6.1.2:工作报告
工作报告是对流程轨迹的详细描述，它是用表格的方式展现出来的。

点日志连接就可以进入该工作的节点表单中去。
6.6.1.3:工作轨迹
打开工作轨迹图，

6.6.1.4:流程附件

如果流程中有具有附件字段的流程才能显示流程附件。

6.6.2:数据分组分析
有5大部分组成、查询条件、显示内容、分析内容、图形显示控制、数据区域。
6.6.2.1:数据表格分组分析

点详细信息就是对数据的挖掘分析。

6.6.2.2:柱状图数据分析

此类图形形象的多用于分析数据的多少。
6.6.2.3:丙状图形分析

此类图形形象的多用于分析数据的组成部分。

6.6.2.4:折线图分析

此类图形形象的多用于分析数据增长变化以及数据的波动情况。

6.6.3:交叉报表
6.6.4:对比分析	
略
第7章:系统维护&流程服务


7.1:系统设置
7.1.1:全局设置

修改D:\ccflow\trunk\CCFlow\web.config中的配置，现在把其界面化了。 

7.1.2:系统枚举值

全局的枚举值维护.
7.1.3:编码表

系统中的编码表，也称为字典表，是用户在设计表单中维护的。
7.1.4:JS校验库

《省略》
7.1.5:全局变量

用于表单中的全局变量。
7.1.6:功能执行

独立执行一个功能，每个功能后都有详细的功能执行说明，仔细的阅读这些功能说明它会对您的流程设计有帮助。
7.2:组织结构
主要是对部门、岗位、人员、人员与部门、人员与岗位之间的关系维护。
这些维护是在ccflow独立运行的模式下才可以使用的。在非独立模式下，这些用户、部门、岗位都来自于OA,ERP,GRP…. 系统，这些维护功能都在主系统中。

7.2.1:部门维护

7.2.2:岗位维护

7.2.3:人员维护



7.3:功能性执行
7.3.1:如何把数据批量的调度到流程数据中?
应用背景: 
在系统实施中，已经有了一批流程已经在机器外走完了。如何把这些流程记录到系统中去以方便统计与查询，如果让用户在走一遍流程显然是不合理的。这是就要用户流程导入功能。
这种数据分为两种情况：已经走完的流程与指定走到一个节点的流程。流程导入以上excel数据为载体导入到ccflow系统中去。

实现方式:

7.4:超级用户admin对运行流程的数据监控与调度
7.4.1:运行中的流程查看
7.4.2:强制删除
7.4.3:强制终止
7.4.4:强制跳转
7.4.5:回滚已完成的数据

第8章:高级开发(深度了解ccflow)
8.1:类设计与数据库设计命名规则
总体规则
1， 以英文命名，每一个字母大写，提倡用简写。比如Emp 人员 Dept 部门 Station 岗位。
2， 如果英文名称太长，或者不常用可考虑用中文命名，建议用中文的缩写。比如管理机关GLJG。
3， 对于类与表的命名必须有前缀，比如BP.Port.Dept 类名， 表名为Port_Dept.。
4， 前缀命名尽量简单。比如考核命名空间英文名称为Check 空间可以命名为CH。共用的类英文名称为Public 可简写为 Pub.
类库设计规则：
1， 格式为 BP+前缀+类名。比如：BP.Port.Emp 人员类。
2， 属性命名与字段命名相同。特殊属性可以遵守总体命名规则。
3， 类库的倒数第一个命名空间要与要与物理表的前缀一致。比如：物理表考核项目。
BP.CH.CheckIiems。物理表为 CH_CheckItem。
4， 如果一个属性是外部实体或者枚举类型，以His 开头。 比如在类人员中的部门类HisDept. 
5， 方法命名规则，遵守总体命名规则的 第1，2条。
6， 变量的命名规则，字母小写，以下划线开头。比如： age 年龄。addr 地址。要求每一行都要有注释。
数据库设计命名规则:
1, 物理表命名格式 前缀+“_”+对应的类名。部门操作员 Port_Emp,  Port_Dept ,CH_CheckItem. WF_Flow,
2，视图命名格式。 “V_” + 前缀 + “_” +对应的类名。V_CH_CheckItemExt。
3,  存储过程命名规则“Pro_” + 前缀 + “_”+过程名称. 比如Pro_Sys_Init. 
4， 函数命名规则 “Fun” + + 前缀 + “_”+函数名. 比如：Fun_Sys_GenerOID.
5,   外键字段命名规则 “FK_” +对应的物理表类名. 
比如：在人员表(Port_Emp)中表示部门的字段 FK_Dept. 同事一看就知道，这个字段是外键，并且它的对应到Dept这个类的物理表上。
8.2:表结构与流程运行机制
     1, CCFlow有自动修复数据表功能, 所以表的字段的变化不需要用户干预由ccflow自动完成. 所以如果您看到sql的错误,在执行一般就可以解决，如果解决不了，就执行一次数据库修复工具。
    2, CCFlow有自动增加字段备注功能，所以每个字段的中文名称都已经增加了数据表的字段的备注属性上了,请注意对照，以方便您阅读ccflow.
    3, 了解CCFlow的表结构是您二次开发的基础，所以ccflow的高级用户需要熟悉每个表，掌握必要的表结构. 但是没有必要全部掌握。

    4, CCFlow表命名规则是 前缀+"_"+表名.  大多以英文缩写或者，拼音大写组成. 比如: Port_Emp 人员表. WF_Flow 流程表。

CCFlow表分为框架表、流程规则描述表、流程数据运行表、公共表4大类:
-------------------------------------------------------------------

8.2.1:BP框架表.
   通常以Sys_ 与 Port_ 开头. 也可以称为ccflow系统表. 它是存储系统运行的基础信息. 没有必要多了解它们.
    
   列举如下:
    Sys_MapData: 映射主表
    Sys_MapAttr: 字段表
    Sys_MapDtl:  表单映射从表.
    Sys_MapExt : 表单映射扩展信息表
    Sys_MapFrame :表单框架表
Sys_MapM2M: 多对多的关系表
Sys_FrmAttachment: 表单附件表
    Sys_FrmImg: 表单图片表
    Sys_FrmImgAth: 图片附件表.
    Sys_FrmLab: 表单标签表
    Sys_FrmLine: 表单线表.
    Sys_FrmLink: 表单连接.
    Sys_FrmRB: 表单单选按钮.
    Sys_GloVer: 全局变量表.
    Sys_GroupField: 表单字段分组表. 
    Sys_Log:日志表
    Sys_Serial : 序列号生成记录表.
    Sys_Enum: 枚举信息表.  SELECT * FROM SYS_ENUM WHERE ENUMKEY='WFState'
    Sys_EnumMain: 枚举信息主表.
    Sys_SFTable :自定义表
    Sys_UserRegedit : 用户注册信息表.
    Sys_CField: 查询字段选择信息存储表.  
    Sys_Config: 系统配置表. 
    Sys_Contrast: 统计分析表:
    Sys_DefVal: 默认值表,快速填写大块文本时临时信息存储. 
8.2.2:组织结构表
  Port_Emp: 操作员表.
    Port_Station: 岗位表
    Port_Dept: 部门表
    Port_EmpStation: 人员岗位表.
    Port_EmpDept: 人员部门对应表.
Port_Unit: 集团公司表,对于集团类的用户有效.
8.2.3:ccflow流程规则描述表（流程模版表）.  
用来存储流程配置的基础信息。 以 WF_ 开头.
   列举如下:
    WF_FlowSort : 流程类别表.
WF_Flow : 流程表.        
    WF_FlowEmp :  可控制流程的人员表.
    WF_FlowNode : 流程的节点表.
    WF_Node : 节点表
    WF_NodeStation : 节点岗位(能够访问该节点的岗位.)
    WF_NodeDept : 节点部门表(能够访问该节点的部门)
    WF_NodeEmp : 节点人员表(能够访问该节点的人员)
    WF_NodeFlow: 节点了流程表(在此节点上能够调起的子流程)
WF_NodeReturn : 可退回到的节点(一个节点能够退回的节点,多对多的关系.)
WF_BillTemplate 单据表
    WF_BillType 单据类型表 
    WF_Cond :条件表 (方向条件，流程完成条件，节点完成条件)
    WF_Direction :方向表
    WF_Event : 事件表(节点事件，流程事件)
    WF_FAppSet : 应用配置表(可以配置调用第三方的数据)
    WF_Frm 流程表单.
    WF_FrmNode : 流程表单与节点对应关系表. 
    WF_LabNote : 标签用在流程设计器的标签. 
WF_Listen : 消息收听配置表. 详细请 baidu "CCFlow消息收听"
WF_Rpt : 流程报表设计
    WF_RptAttr : 流程报表属性
    WF_RptEmp : 报表可访问的人员
    WF_RptStation : 报表可访问的人员

8.2.4:CCFlow流程运行控制表(流程引擎控制表). 
WF_GenerFH : 分合流信息注册表，对于是分合流的流程才有效，发起一条分合流，就多一条数据在此。WF_GenerWorkFlow : 流程注册表
    WF_GenerWorkerlist : 节点工作人员表.(流程运行完成后此记录就被删除了) 
WF_Bill : 单据信息存储表.
WF_CHOfFlow : 流程考核信息表.
WF_CHOfNode : 节点考核信息表.
    WF_Emp  : 流程人员配置信息表 
    WF_ForwardWork : 转发信息存储表.
    WF_RememberMe : 投递路径记忆表, 请baidu "CCFlow智能投递"
    WF_ReturnWork : 退回信息存储表
WF_M2M : 一对多的关系存储表.
    WF_SelectAccper : 选择接受人
8.2.5:ccflow流程数据存储表与视图
1, 此类的表是以ND开头的，由CCFlow自动创建自动删除的。
2, 每一个节点对应一个节点表单，每个节点表单对应一个表。
3, 节点表单的物理表的规则是”ND”+int.Prase(流程编号)+”两位的顺序号”, 比如流程编号为010 则开始节点表单编号为 ND1001。 
4, CCFlow取所有节点表单字段的合集，形成一个表以ND+int.Prase(流程编号)+’Rpt’ 。
5, 流程轨迹表 NDxxxTrack，用来记录流程运行轨迹的数据表，也叫流程日志表，可以查看流程轨迹图，流程轨迹表。
8.2.6:公共字典与Demo表. 
大多以Pub , CN开头，以Demo_ 开头的是演示数据。
    比如: 城市，省份，片区，年月，工作日. 这里不介绍了. 
    如果您对以上的表结构在大概的认识，您可以阅读如下文件了.	
了解ccflow数据表运行机制，为自己项目做高级的查询与二次开发(开发进阶篇).

8.3:流程生命周期（创建、运行、数据归档）
8.3.1:流程创建时
   流程表 WF_Flow,  节点WF_Node.
   第1步： 流程自动生成一个三数数的流程编号. 比如: 001. 
   第2步： ccflow自动生成开始与结束两个节点. 节点编号为 101 与 199. 如果在有创建节点时，节点编号就为 102, 103 ....
   第3步： CCFlow会为每个节点生成一个物理表，这个节点的信息存储这个表里,格式为 “ND” + 节点编号，比如:ND101,ND199.
      每个节点表都有相同的字段.
      比如: OID工作ID, RDT记录日期, Rec记录人,CDT,完成时间. NodeState 节点状态.
      开始节点比较特殊, 它多一个 WFState 字段. 就是流程状态,用来记录流程运行的状态.
   第4步： 建立一个流程 WF_Flow,插入一条流程数据. WF_Node 插入n条节点数据.     
   第5步： ccflow会产生一个流程数据表,系统产生一个"ND" + 流程编号+"Rpt" 命名的表, 比如:ND1Rpt 它是流程数据表。
   它把所有节点字段的汇总集合形成的一个表.流程在启动后，运行中，完成后，这个表的数据一直跟随流程运转而更新.所以您可以查询到该流程的任何数据在这个流程表中。
   这个流程的扩展字段有。
字段英文名称	中文名	说明
OID	工作ID	
FID	流程ID	
Title	标题	
BillNo	单据编号	一个流程的顺序号
WFState	流程状态	流程状态
CDT	当前日期	
Emps	当前可操作人员	
FK_Dept	发起人部门	
FK_NY	年月	
FlowDaySpan	流程时间跨度	从开始发起到流程结束
FlowEmps	参与的流程人员	参与整条流程上的人员，人员编号用逗号分开。
FlowEnder	结束人	最后处理流程的人
FlowEnderRDT	结束日期	流程的结束日期
FlowStartRDT	发起流程日期	发起流程日期
MyNum	个数	恒等于1，用于分析。

   第6步： CCFlow会产生一个节点视图，V+流程编号. 比如:V001.  这个视图就是把本流程中的各个节点数据，相同的字段都汇总出来。
      事例如下:
  CREATE VIEW [dbo].[V001] /* WorkFlow:测试流程 Date:2011-07-30 */ 
       AS 
       SELECT '101'+'_'+CAST(OID AS varchar(10)) +'_'+CAST(FID AS VARCHAR(10)) AS MyPK, '101' AS FK_Node,OID,FID,RDT,substring(RDT,1,7) AS       FK_NY,CDT,Rec,Emps,NodeState,FK_Dept, 1 AS MyNum FROM ND101 
       UNION 
       SELECT '199'+'_'+CAST(OID AS varchar(10)) +'_'+CAST(FID AS VARCHAR(10)) AS MyPK, '199' AS FK_Node,OID,FID,RDT,substring(RDT,1,7) AS          FK_NY,CDT,Rec,Emps,NodeState,FK_Dept, 1 AS MyNum FROM ND199 
      GO 
    对于开发时效考核的朋友大用用处，可以统计每个节点用的天数，规定完成的天数，完成的工作量。
   第7步：ccflow会修复流程数据视图。V_FlowData 。 这个视图就是union 所有的流程数据表，形成的视图，如果要对全体流程执行查询，统计与分析用这个视图非常方便。
8.3.2:流程运行时. 
   分合流流程注册表: WF_GenerFH 
   流程注册表: WF_GenerWorkFlow 
   工作人员表: WF_GenerWorkerlist 
   1. 启动一个流程后，ccflow自动产生一个WorkID, 一个流程一个WorkID, 并且处开始节点表(ND101)中插入一条数据, WFState=0 流程状态=0 表示运行中.
   2. 启动一个流程后，就产生一条数据，放在WF_GenerWorkFlow 
   3. 发送一个步骤后,就把接受的工作人员放入WF_GenerWorkerlist . 
   4. 流程运行完成后，就把两个表中的这个 WorkID 的数据清除. 
   5, 在流程数据表里(ND1Rpt)中, 每个节点有新采集的数据就会copy到此表中. 
   所以结合流程数据表,与当前的这两个表，您可以查询出来想要的数据满足二次开发.    
8.3.3:流程完成后(数据归档).
    流程完成后，就与 WF_GenerWorkFlow ,WF_GenerWorkerlist 没有关系了。   
    所以查询流程数据从，流程数据表里，或者从节点数据表里查询. 比如: ND101, ND102, ND199, NDRpt. V001 。
开始节点的流程状态=1 , 表示此流程已经完成。
8.3.4:数据查询
我们知道了ccflow的数据产生规则，以下是经常用到的ccflow数据查询方法

   要想二次开发您需要熟悉如下查询方法。
   查询待办一个人的待办工作:
   SELECT * FROM WF_GenerWorkerList WHERE FK_Emp='zhoupeng' and IsPass=0 AND IsEnable=1
   查询在途工作:
   SELECT * FROM WF_GenerWorkerList WHERE FK_Emp='zhoupeng' and IsPass=1 AND IsEnable=1

   查询一个人的一个流程的历史处理工作。
   SELECT * FROM V_FlowData WHERE FlowEmps LIKE ',zhoupeng,' and WFState=1

   如果对于整个流程的查询那就查询视图。
   SELECT  * FROM V_FlowData 

8.3.5:利用ccflow流程数据，为客户开发一个高级流程查询页面。
如果通用查询界面满足不了您的要求，您需要自己开发一个查询界面来完成用户的查询需要，下面讲解如何开发一个高级个性化的查询界面。阅读如下内容，需要您了解了ccflow的数据表结构，流程数据存储结构基础之上。
如果您是独立运行模式，使用的ccflow的整体界面，那就修改ccflow主菜单文件D:\ccflow\trunk\CCFlow\DataUser\XML\BarOfTop.xml


设置Url=””,  在OnClick=”” 增加一段js代码让其转入您的查询界面中去。
    
在做您个性化的查询时，您可能需要调用如下接口：
流程轨迹图： 
http://youserverIP/ccflow/WF/Chart.aspx?WorkID=943&FK_Flow=008&FID=0

流程工作报告:
http://youserverIP/ccflow/WF/WFRpt.aspx?WorkID=943&FK_Flow=008&FID=0

    表单附件
如何打开表单附件需要您查询了解表单设计器，多个附件的存储。在这里简述如下：
首先要明确要查询那个节点上的附件，您能明确节点ID。
查询物理表 SELECT * FROM Sys_FrmAttachmentDB WHERE RefPKVal=工作ID AND FK_MapData='ND'+节点编号



8.4:功能调用(二次开发SDK)
8.4.1:说明概要
1, 您的系统与ccflow交互是通过Url 与参数约定的，比如：要在您的系统里登陆ccflow里面的某些功能。就需要按照一定的约定规则执行。
2， 参数分为基本参数、必用参数与可用参数，基本参数有三个 UserNo,(用户编号) SID(登陆ID号). DoWhat(执行标记). 比用参数是根据DoWhat 来确定的，比如您要启动一个流程就需要FK_Flow这个参数。可用参数是根据。
3，根据您需要的功能，查询参数列表。
访问位置: http://yourServerIP/ccFlow/WF/Port.aspx .

8.4.2:耦合案例效果
更多的耦合案例效果图，请参考: D:\ccflow\doc\图片介绍\耦合效果图



8.4.3:功能列表

编号	名称	可选参数	说明	内容说明
Login	登陆	无	Port.aspx?UserNo=001
&SID=123323
&DoWhat=Login	系统登陆
LoginSmall	精简界面	同上	Port.aspx?UserNo=001
&SID=123323
&DoWhat=LoginSmall	同上
Start	发起	无	Port.aspx?UserNo=001
&SID=123
&DoWhat=Start	调用发起工作界面，显示当前用户能够发起的工作列表。
StartSmall	发起指定
的流程	FK_Flow	Port.aspx?UserNo=001
&SID=123
&DoWhat= StartSmall	
&FK_Flow=001	调用简洁的流程发起界面，没有头部与尾部。
Emps	通讯录	无	Port.aspx?UserNo=001
&SID=123323
&DoWhat=Emp	调用通讯录


EmpsSmall	精简界面	无	Port.aspx?UserNo=001
&SID=123323
&DoWhat=EmpSmall	调用通讯录

EmpWorks	待办工作	FK_Flow
(可选)	Port.aspx?UserNo=001
&SID=123
&DoWhat=EmpWorks	打开我的工作列表。
没有FK_Flow列出全部，有就列出指定的流程。
EmpWorksSmall	待办工作(精简界面)	同上	Port.aspx?UserNo=001
&SID=123
&DoWhat=EmpWorksSmall	同上
Runing	在途工作	FK_Flow
(可选)	Port.aspx?UserNo=001
&SID=123
&DoWhat=Runing	打开我的在途工作列表。
没有FK_Flow列出全部，有就列出指定的流程。
RuningSmall	精简界面	同上	同上	同上
FlowSearch	流程查询	FK_Flow
(可选)
Key查询关键字(可选).
流程表里外键、枚举字段(可选)。	Port.aspx?UserNo=001
&SID=123
&DoWhat= FlowSearch
&FK_Flow=006 (可选)
&Key=文本框中的关键字 (可选)
&枚举字段n=值n (可选)
&外键字段n=值n (可选)	调用流程数据查询功能。
如果FK_Flow为空就调用流程查询主界面。否则调用指定流程编号的流程。
在调用指定流程查询功能时，可以传入按照关键字查的参数Key, 与外键，枚举值指定的参数，作为查询条件。
FlowSearchSmall	精简界面	同上	同上标记修改成FlowSearchSmall	同上
FlowFX	流程分析	同上	同上	同上
DealWork	处理
指定
的工作	FK_Flow
WorkID
字段值(可选)	Port.aspx?UserNo=001
&SID=123
&DoWhat=DealWork
&FK_Flow=001
&WorkID=10001
&字段名称=字段值	处理工作ID为10001的工作。
字段值参数是可选的。
DealWorkInSmall	处理
指定
的工作
(简洁窗口)	同上	同上	同上只是调用简洁窗口。

8.4.4:常用的测试案例
--调用待办工作.
http://127.0.0.1/ccFlow/WF/Port.aspx?UserNo=hq&SID=123&DoWhat=EmpWorks&FK_Flow=006

--调用发起工作主要界面.
http://127.0.0.1/ccFlow/WF/Port.aspx?UserNo=hq&SID=123&DoWhat=Start

--发起指定的流程. 没有参数.
http://127.0.0.1/ccFlow/WF/Port.aspx?UserNo=hq&SID=123&DoWhat=Start&FK_Flow=006

--发起指定的流程. 并且传入参数，比如目的地字段. 也可以是合同编号......
http://127.0.0.1/ccFlow/WF/Port.aspx?UserNo=hq&SID=123&DoWhat=Start&FK_Flow=006&mudedi=shandongjinan

--发起指定的流程(简洁页面).  
http://127.0.0.1/ccFlow/WF/Port.aspx?UserNo=hq&SID=123&DoWhat=StartSmall&FK_Flow=006

--发起指定的流程(简洁页面). 并且传入参数，比如目的地字段. 也可以是合同编号。
http://127.0.0.1/ccFlow/WF/Port.aspx?UserNo=hq&SID=123&DoWhat=StartSmall&FK_Flow=006&mudedi=shandongjinan

--调用流程查询 无参数。
http://127.0.0.1/ccFlow/WF/Port.aspx?UserNo=hq&SID=123&FK_Flow=006&DoWhat=FlowSearch

--调用流程查询 带有关键字的。
http://127.0.0.1/ccFlow/WF/Port.aspx?UserNo=hq&SID=123&FK_Flow=006&DoWhat=FlowSearch&Key=11233

--调用流程分析. 
http://127.0.0.1/ccFlow/WF/Port.aspx?UserNo=hq&SID=123&DoWhat=FlowFX&FK_Flow=016

--处理指定的工作，
http://127.0.0.1/ccFlow/WF/Port.aspx?UserNo=hq&SID=123&DoWhat=DealWork&FK_Flow=006&WorkID=48

--处理指定的工作，带有参数
http://127.0.0.1/ccFlow/WF/Port.aspx?UserNo=hq&SID=123&DoWhat=DealWork&FK_Flow=006&WorkID=48&mudedi=jinan

--处理指定的工作(利用简洁界面)，
http://127.0.0.1/ccFlow/WF/Port.aspx?UserNo=hq&SID=123&DoWhat=DealWorkInSmall&FK_Flow=006&WorkID=48

--处理指定的工作(利用简洁界面)，带有参数
http://127.0.0.1/ccFlow/WF/Port.aspx?UserNo=hq&SID=123&DoWhat=DealWorkInSmall&FK_Flow=006&WorkID=48&mudedi=jinan

8.5:采用sdk模式的开发
 CCFlow已经足够强壮与强大，不建议采用SDK的模式开发。
8.5.1:什么是ccflow的sdk的开发模式？
Sdk的开发模式就是应用CCFlow的DDL类库，或者是项目工程集成于自己项目中的一种开发模式。
在项目中直接调用ccflow类库开发接口的一种设计模式，而非采用调用ccflow功能模块的操作方式。

8.5.2:什么情况下用户sdk模式的开发？
如下情况可用到sdk的开发模式：

表单超级复杂ccform满足不了用户的应用需求，也不能使用嵌入方式的表单实现。
业务逻辑超级复杂，ccflow的事件也不能满足用户的需要(一般情况不存在)。
8.5.3:SDK模式开发环境设置
8.5.3.1:BS模式下环境设置:
第1步：引用类库
引用BP.En30, BP.WF, BP.Web.Controls30，BP.OS 类库,
这些类库位于D:\ccflow\trunk\Components

引用必要的dll  位于D:\ccflow\DLL 在您编译时缺少什么就引用什么。

第2步：整理前台资源
把CCFlow Web工程下的重要文件目录copy您的项目中去。
D:\ccflow\trunk\CCFlow\ClientBin
  D:\ccflow\trunk\CCFlow\WF
  D:\ccflow\trunk\CCFlow\DataUser

第3步：整合配置文件
把web.config 中的  <appsetting> 节点之间的部分copy到您的 web.config中去。
8.5.3.2:CS模式下环境设置:
第1步：引用类库
引用BP.En30, BP.WF, 类库,这些类库位于D:\ccflow\trunk\Components
 
第2步：整合配置文件
把web.config 中的  <appsetting> 节点之间的部分copy到您的项目配置文件中去。
  
第3步：装载配置文件
参考D:\ccflow\trunk\CCFlowServices\Glo.cs 方法把配置信息调入到ccflow系统中去。
8.5.4:获取ccflow数据(SDK)
说明：接口在源程序(BP.WF. Dev2Interface.cs)上有详尽的描述.
获取数据是如何根据您自己的需要，通过ccflow的接口获取想要的数据。
比如：发起流程，待办工作，在途工作。

类名：BP.WF. Dev2Interface

名称	静态方法	参数	返回值
获取当前操作员可以发起的流程集合	DB_GenerCanStartFlowsOfEntities	无	BP.WF.Flows
同上	DB_GenerCanStartFlowsOfDataTable
	无	DataTable
获取当前操作员的待办工作	DB_GenerEmpWorksOfDataTable	Fk_flow 流程编号	DataTable
获取当前操作员的在途工作	DB_GenerRuningOfEntities	无	GenerWorkFlowExts
同上	DB_GenerRuningOfDataTable	无	DataTable
8.6:流程发起参数传递
流程发起节界面（MyFlow.aspx,MyFlowSmall.aspx, MyFlowSmallSingle.aspx）会经常被如下功能调用。
一个流程被集成的系统调用。
一个流程结束后，唤起另外一个流程。 
调用方式传递：
发起一个流程 MyFlow.aspx?FK_Flow=流程编号&FK_Node=开始节点编号。
如果向这个流程的节点表单的文本框内，传递一些预订的数据就按如下格式。
MyFlow.aspx?FK_Flow=流程编号&FK_Node=开始节点编号&Fields=值。
比如：从项目列表中增加一个连接发起项目施工流程就按如下约定。
MyFlow.aspx?FK_Flow=001&FK_Node=101&PrjNo=GC001&PrjName=我的项目。
这样用户在发起这个流程时就会把项目编号，项目名称传递到用户的表单上去，您可以解决主表的参数传递问题，但是ccflow没有解决如何把数据传递到从表，如果需要从表的数据预制就需要根据表单事件来完成。
    其它：
用户在第一个节点保存后，ccflow把记录表单采集的数据到草稿里，每个人，每条流程只有一个草稿，如果您要想删除这个草稿，就如下规则。
MyFlow.aspx?FK_Flow=001&FK_Node=101&IsDeleteDraft=1
如果您想删除草稿还想传递参数，按照如下格式。
MyFlow.aspx?FK_Flow=001&FK_Node=101&IsDeleteDraft=1&PrjNo=GC023&PrjName=我的项目。
8.7:SDK开发案例
详细请参考：

第9章:演示&学习环境
演示&学习环境是入门ccflow的基础，本章节系统的讲述的ccflow演示环境中的各个应用场景与类型。
请按如下步骤创建这个演示&学习环境:
第一步：更新最新的代码到本机。特别说明这些表单模板位于D:\ccflow\trunk\CCFlow\Data\FlowDemo 下。
第二步：建立一个空白的数据库，比如：CCFlowDemo。
第三步：修改D:\ccflow\trunk\CCFlow\Web.config 中的AppCenterDSN数据库连接设置，让其连接到CCFlowDemo.
第三步：输入：http://localhost/ccflow/， 系统就会进入数据库初始化化界面，点下一步就可以了(系统默认是安装演示环境，当然也可以不选择安装)。
9.1:演示环境的组织结构
以下组织结构可以通过SQL来获得:
SELECT * FROM Port_Dept
SELECT * FROM Port_Station order by StaGrade 
SELECT A.*,B.Name FROM Port_Emp a, Port_Dept b WHERE A.FK_Dept=B.No
SELECT a.FK_Emp, b.Name , a.FK_Station, c.Name  FROM Port_EmpStation a, Port_Emp b, Port_Station c WHERE A.FK_Emp=B.No and a.FK_Station=c.No


部门：
编号	部门名称
01	总经理室
0101	市场部
0102	研发部
0103	服务部
0104	财务部
0105	人力资源部

岗位：
编号	岗位名称
01	总经理
02	市场部经理
03	研发部经理
04	客服部经理
05	财务部经理
06	人力资源部经理
07	销售人员岗
08	程序员岗
09	技术服务岗
10	出纳岗
11	人力资源助理岗
01	总经理
02	市场部经理

人员信息：
成员编号	成员名称	岗位编号	岗位名称
fuhui	福惠	09	技术服务岗
guobaogeng	郭宝庚	10	出纳岗
guoxiangbin	郭祥斌	04	客服部经理
liping	李萍	06	人力资源部经理
liyan	李言	11	人力资源助理岗
qifenglin	祁凤林	03	研发部经理
yangyilei	杨依雷	05	财务部经理
zhanghaicheng	张海成	02	市场部经理
zhangyifan	张一帆	07	销售人员岗
zhoupeng	周朋	01	总经理
zhoushengyu	周升雨	07	销售人员岗
zhoutianjiao	周天娇	08	程序员岗

9.2:流程演示环境
CCFlow根据流程模式为类别，为您制作了各式各样的流程。在您设计流程需要帮助时您就可以把您的需求与这些流程模式进行对照，比着葫芦画葫芦就可以轻松完成了，在以后ccflow为继续修改、完善这些流程应用 ，它就是各位学习ccflow的样本。

9.2.1:线性流程
财务报销流程:

请假流程:

9.2.2:同表单分合流

9.2.3:异表单分合流
部门年计划提交：中具有一个子线程节点。


新航线考察: 具有多个子线程类型的流程



9.2.4:父子流程
父子流程是线形流程的一种，将来后会去掉父子流程的概念。
9.3:表单演示环境


在演示&学习的表单库里，CCFlow提取了各种类型的应用模式，要想全面的掌握与学会CCForm要从这里入手。了解与应用每一种应用模式您就会成为CCForm的高手。
    
9.3.1:功能展示表单
表单元素：

在这个表单中，您可以了解到每个表单元素（也叫表单控件）是如何展示的，熟悉每个表单元素的特征，在以后表单的设计中，您都会用到。

主从表：

    主从表是表单中经常用到的数据采集与展现模式，对于主从表的数据自动填充功能是您必须要熟悉的。
    Ccform 是利用字段的扩展功能利用ajax技术实现主从表的自动填充，有助于解决数据采集用的重要问题。
9.3.2:企业资质申请表单
省略
9.3.3:经典表单
省略
9.3.4:航空考察表单
省略


第10章:单元测试
单元测试是保证ccflow代码稳定健康的基础。

10.1:什么是单元测试？
我们经常会遇到这样的问题：
第一、当我修改一段代码时，修改后不知道会对那些方法，哪些功能造成影响，我需要手动的把调用此段代码的功能测试一遍才能知道。
第二、写一个方法为了检查此方法的正确性，我需要手工的跟踪调试，与我预期的结果对照才能发现问题。
以上两个问题都涉及到手工的调试代码，查看数据源数据手工的去检查，去测试，每次变化后都要重新测试。
这样造成时间与精力的浪费，手工的检查也会出现错误，能否写一个方法自动去检查它，比如发送一个工作，我知道我期望得到的数据结果是什么，我就可以写一段代码，来执行发送动作，用代码来检查数据存储是否符合我的预期，这就是单元测试。
10.2:单元测试类库的组成
单元测试类库有2个类库与一个应用程序组成的。
10.2.1:程序截图


10.2.2:主应用程序 TestingApp

批量的运行单元测试



运行单个单元测试


选择一个单元测试后，点Do按钮，就可以得到执行结果，如果执行失败，一定要找原因，有可能是您在编写代码时影响到其他的地方。

10.2.3:单元测试 BP.TestCase
概要说明：
1, 每一个文件对应一个单元测试案例。
2, 每个单元测试都是从基类BP.CT.TestBase集成下来的.
3, 每个单元测试有三个状态，分别是：测试成功的、编辑中的、错误的。

10.2.4:测试Demo类库BP.Demo


10.3:单元测试覆盖的范围

10.3.1:流程属性
10.3.2:节点属性
10.3.3:基础功能
10.3.4:流程API


10.4:如何启动单元测试？
请按照如下步骤启动单元测试：

打开解决方案。
把TestingApp设置为启动项目。

1，Ctrl+F5运行解决方案。
10.5:如何增加一个单元测试？
第一步：复制模板类 TestCaseTemplete.cs 。
第二步：修改类的名称与描述
第三步：编写详细的测试步骤描述，并实现逻辑代码。
请参考Send023.cs 单元测试，在动作执行后，仔细的检查每个数据是否符合你的执行预期。



第11章:CCFlow技术文摘
11.1:综合类
11.1.1:经典问答
问：ccflow有没有草稿？
RE: 草稿的概念是对开始节点来说的，一个人一个流程只有一个草稿。
比如：在启动一个流程时，现在ccflow就检查开始节点是否有WFState=0的记录，如果没有就ccflow就产生一个workid然后插入一条数据WFState=0放入开始节点表单表里，如果有就调出来这条记录。
这时如果用户不发送直接关闭退出，下一次在进入ccflow就把这个数据调出来，发送了这个WFState=0。
11.1.2:ccflow如何提高工作流程管理系统运行效率？
关键字：工作流程管理系统,workflow,bpm,执行效率,缓存.
     CCFlow通过如下方提高业务流程系统执行效率。
缓存机制
1, 什么情况下用到缓存?
   有以下几条缓存数据的规则。 
  1, 数据被频繁利用，但是不经常更新,数据量不太大. 
      比如人员、岗位、部门。
   2, 数据在同一个过程中经常利用,比如:流程对一个实体进行运算. 它经常被各个方法所使用.
     比如纳税人流程中: 纳税人的信息 \ 土地流程中的土地信息.  
  3, 用户的个人信息，比如他的岗位集合，部门集合..... 

2 , 缓存分类.

   全局级的: 在application 中应用. 比如:部门、岗位、人员、持久化存储的映射.
   用户级的. 在session 中应用. 一个操作员的个人信息.
   临时级的. 临时应用，在各个过程中应用，一个操作中消亡。


3, 缓存怎么在 CCFlow工作流引擎中表现?
 
   1, 系统启动时，自动的把一个常用的数据调入到  全局级的缓存区。
   2, 用户登陆后，把该用户的岗位、部门集合放入到 用户级的缓存区.
   3, 系统在运算时,大部分数据已经被加工处理好，大大减轻了服务器的负担。


事先计算:
事先计算就是把能够计算得到的属性在流程设计时提前计算出来，比如：节点的位置，它是一个枚举类型，开始节点、中间节点、结束节点。如果在运行中计算会消耗服务器的资源，如果在设计阶段计算好，就会节省这笔开销。
这些事先计算包含多个方面，比如：表单是否有明细、是否有框架、是否有扩展应用。。。。。
XML 数据的缓存
   系统启动起来后就会把xml数据调入到缓存处理,节省了大量的IO 操作。
参数执行：
    多达95%以上的sql 都是用参数执行的，您可以通过监控工具捕获到它们。Ccflow是运行在bp框架上的，所有的实体类，都是放在SQLCash 这个类中，所有的update,delete,insert,select 操作都是采用的参数执行，生成的sql放入缓存里。

11.1.3:ccflow向流程开始节点表单传输数据方法大全
在启动开始节点时，通常会向其发起点(流程的第一个点)传输一序列值，来减少用户的输入或者处理特定业务。下面把这些特定的方法总结汇总如下。

利用url传输数据给表单：
事例：MyFlow.aspx?FK_Flow=001&FK_Node=101&PrjNo=GB1002&PrjName=项目名称.
解释：利用Url的方式传递值，Key就是表单的字段名，如果一致ccform 就是自动获取它们把值放入表单控件里。
这种方式适用于数据量比较少，没有从表的值。

把指定物理表的一列值传递给表单：
事例：
MyFlow.aspx?FK_Flow=001&FK_Node=101&FromTableName=Prj_Main&FromTablePK=No&FromTablePKVal=GB1001
解释：利用特定的标记传递table名称，这个table的主键列名称，指定的行数据。 系统就会自动的生成一个sql 查询到这个行数据。
Select  * from FromTableName  where FromTablePK =’ FromTablePKVal’.
如果查询不到数据，就会抛异常。
查询到数据就会把这一行的数据根据列名与表单属性名称相对应的copy上去。
这种方式适用于数据量比较大数据传递。

其它流程节点通过url转向，转向到开始节点：
应用背景：一个流程A结束后，根据条件它要启动另外一个流程B，对于A流程结束点的数据（主表数据，从表数据，附件数据）都要传递到B流程的第一个节点上去，类于ccflow节点之间数据传递。
事例：
在A流程节点属性中->配置 ->成功发送后转向方式:转向指定的url 转向处理内容:MyFlow.aspx?FK_Flow=001&FK_Node=101 这种方式系统就会直接把A流程结束节点的数据复制到B流程的开始节点上去。这些数据包括: 主表、多个从表、附件数据。Ccflow采用静默的默认的传递。实现这些方法请参考BP.WF 中的Flow.cs 类中的NewWork() 方法。

删除草稿：
ccflow草稿的概念: 当启动一个流程时，ccflow就会为当前操作人员第一个节点表单插入一条数据，用户点保存时，就会更新这条数据，这个NodeState=0，做为草稿，如果发送出去了，NodeState=1，就变成了节点表单的历史数据了。
如果有了草稿ccflow就会把这个草稿调出来显示给用户。也就是说当前打开当前点时草稿就产生了。
草稿的产生是因为用户在开始节点时，数据了数据，保存了但是没有发送。
如何删除草稿：
事例： MyFlow.aspx?FK_Flow=001&FK_Node=101& IsDeleteDraft=1 
说明：删除主表草稿数据，从表草稿数据，附件数据。



11.1.4:常见IE问题.
在您部署ccflow到远程服务器时，如果会遇到不论用那个用户登录进去都是Guest的情况，折腾了一天。最后，从工具-》internet选项-》高级-》重置IE。关闭所有打开的界面，重新启动IE就好了。
原因在分析中。。。。。。。
11.1.5:使用svn下载开源驰骋工作流程管理系统，工作流程引擎
1，请加入ccflow技术支持群，下载一个svn 安装文件（也可以在网上搜索一个svn）


2, 按装上 TortoiseSVN-1.7.1.22161-win32-svn-1.msi 安装后需要重启，转入D: 根目录下，在空白处右键。
  点SVN  checkout 菜单。

点ok 后就可以下载ccflow源程序了。
下载后，您可以看到如下文件

在: D:\ccflow\doc 找到安装文档，进行ccflow的安装。


11.1.6:关于ccflow事件与其它表达公式的参数
在整个流程设计过程中，经常用到表达式，有表达式都要有参数，这里总结ccflow的中的参数格式与参数约定。
Ccflow的参数有三种类型：全局参数、表单字段参数、传递参数。
全局参数：
@WebUser.No 当前操作员编号
@WebUser.Name 当前操作员名称
@WebUser.FK_Dept 当前操作员部门.
@WebUser.FK_DeptName 当前操作员部门名称

表单字段参数：
获取方式是:   @+字段名，比如:@WenJianMingCheng 获取文件名称。


传递参数：
获取方式是:   @+参数用 
注意：目前不支持exe与webservices 的调用，但是可以支持url，您可以在url里调用webservices.

关于ccflow对URL的执行支持与注意的开发事项：
1,  CCFlow提供一个内部变量，@AppPath , 它是http://+”host’+虚拟目录. 比如：
您按如下设置：@AppPath/App/DoUrl.aspx 
   ccflow就会把@AppPath解析为 http://127.0.0.1/CCFlow/。

2,  CCFlow支持URL外部参数，一般是在是这种格式的执行
http://localhost/WF/MyFlow.aspx?WorkID=1111&FK_Node=12101&FID=0&FK_Flow=121.
Ccflow就会把RowURL  ？符号后面的数据看作为参数。

在执行您指定的URL里面不能使用BP.Web.WebUser.* 的参数，所调用的类也不能有关于此参数的引用，因为这些信息记录在cookies里面，ccflow的执行是通过webrequest类来执行的，所以就获取不到这些数据。

在执行url是ccflow会自动增加4个系统参数，它们分别是
UserNo,SID,OID,FK_Unit,FK_Dept.  UserNo与SID是为您的URL的执行提供安全检查。

同样URL的表达式与支持@WebUser.*的参数对象。

11.1.7:以子流程结束的工作流程有什么特点？设计时应注意什么事项？
我们知道ccflow有同表单分合流，与异表单分合流，与这之相对应的以子流程结束的流程也是有两种：以子流程结束的同表单分合流，与以子流程结束的异表单分合流程。

对于这两类流程做如下特别说明：
都是有多个线程，与一个主线程的流程。
每个子线程在流程结束后就要检查，当前的子线程是不是最后一个？如果是最后一个就在结束主流程。
1，主流程完成的时间跨度是按所有的子流程都完成来计算。

11.1.8:为什么提倡采用瀑布方式的设计流程？
瀑布的方式就是一个主流向分出多个细流，这种方式也叫树形的方式。
例如：http://bbs.ccflow.org/showtopic-156.aspx
所说有瀑布的方式设计流程就是尽可能的减少合并分支，或者不用合并。因为每个路径所填写的表单是不同的，在每个节点上如果有单据打印，把打印的内容也是不同的。
优点：条理清晰，每个节点表单填写内容明确，在节点单据打印时数据清晰。
缺点：节点太多、 让人感到流程复杂。
瀑布方式的流程设计是规范的流程设计，流程的复杂与否与节点多少没有直接关系。

11.1.9:关于工作流引擎考核的二次开发



11.1.10:ccflow流程设计技巧大全(总结篇)

1,  采用瀑布方式的设计。
2,  尽量采用傻瓜表单。
3,  先设计最后一个表单里所有的字段，然后向前copy。

未完待续

11.1.11:关于工作流程引擎中的岗位的设置的问题
    近来有朋友反馈这样的问题，一个节点需要所有的岗位上的都可以执行，就做了一个岗位全选，此时流程运行是可以的。
    但是过了一段时间后，岗位与人员都做了变化，尤其是岗位增加了。但是此岗位下的人员就不能访问改节点了，需要重新设置一下节点岗位才可以。这样的话所有流程的节点凡是所有岗位都可以访问的都要重新设置一次，这样就给管理人员增加了麻烦。

    为此特提出如下解决方案:
    1, 增加一个岗位编号为 00, 员工岗， 它是一个通用岗位.
    2, 让所有的人员都必须有这一个岗位.
3, 在节点设置时只设置这一个岗位就可以了.

11.1.12:关于流程数据的年度结转方案
关键字: 流程数据 年度结转 工作流引擎 工作流程管理系统 ccflow

客户需求
-----------------
1, 需要减轻数据库的压力.
2, 历史数据可以被查询.
3, 横跨年度的数据与流程可以正常使用。

实现方案:
-----------------
1, 为每个年度建立一套应用程序与数据库.
2, 在每年的12月31号执行数据结转.
3, 新年度的数据库里包含横跨年度的数据与流程,但是要删除已经完成的历史数据.
4, 删除所有历史年度的待办工作,因为它的待办工作都是结转到新年度的数据库里了.

实现步骤:
----------------

1，在每年的12月31号,执行结转。

2，结转之前进行数据库级的备份.
   比如备份文件: ccflow2012.bak.

3, 建立结转年度数据库
   比如: ccflow2012, 然后恢复ccflow2012.bak

4, 建立ccflow应用程序.
   比如: ccflow2012,   http://localhost/ccflow2012/ ,并修改web.config 数据库连接到 ccflow2012数据库.

5, 删除历史年度的查询机上的待办工作:
   在 http://localhost/ccflow2012/ 用admin管理员进入执行 [删除所有上年度的待办工作] 功能.


6, 删除当前年度的已经完成的所有工作:
   在 http://localhost/ccflow/  用admin管理员进入执行 [删除所有本年度的待办工作] 功能.

7, 分别进入两个系统进行测试, 完成.

 

11.1.13:关于工作流引擎取回审批的设计方案与实现过程
需求背景
------------------
0, 本文中尽量避免审批概念，因为在我们认为没有审批节点或者审核节点，任何节点都是数据采集.

1, 取回处理，也可以称呼为提前处理，是对于拥有绝对审批权限的人，为了工作的需要直接的从下属工作人员中取回工作而直接处理。

2，这种做法是违反规范的，但是在一些场景下是需要的。比如:   
   1, 下属长期不处理。
   2, 下属在外地.
   3, 特殊的情况下不需要让特定下属知道此事件.


可能遇到的情况:
-------------------
1, 被取回的点有多个人处理？
2, 什么样的数据范围可以被取回？ 怎么去控制？
3, 工作流程引擎是不完全计算下几步骤的处理人员的.
4, 特殊权利的节点需要，需要指定,并且访问规则 必须是按人员，或者按岗位.


处理方案:
--------------------
1, 此功能需要后台设置与前台处理两大部分.

2, 后台设置，要选择特殊权限的节点，此节点不能是开始节点也不能是第二个节点.

3, 以特殊权限的节点，确定可以取回工作的节点，一个特殊的节点可以对应多个可以取回工作的节点。



CCFlow工作流引擎处理案例.
--------------------
1, 增加了一个类 D:\ccflow\trunk\Components\BP.WF\WF\Personalize\GetTask.cs
   此类映射到WF_Node物理表.

2, 在流程设计器里增加一个工作取回规则设置.
   http://localhost/ccflow/WF/Admin/Personalize/GetTask.aspx ，用来设置取回处理的工作规则.

3, 在前台增加了取回处理工作界面
   http://localhost/ccflow/WF/GetTask.aspx
   它的操作步骤：
   1， 首先选择要处理的流程.

   2,  系统就会列出来可以取回的点，根据系统设置的规则，如果是空的，则此人没有此权限.

4, 取回处理就类于跳转发送，直接放在当前操作人中的待办工作里.


11.1.14:对工作流引擎的数据加密研究, 流程数据的加密方案与实现过程.
需求背景
------------------
1, 流程数据加密是为了防止流程数据被篡改的需要，从而造成对单位的不必要损失。
2, 流程数据篡改是具有管理员身份与非法入侵者，尤其是防范业务人员与具有系统管理员结合做坏事情。
   比如: xxx公司在xx年曾经出现过这样的情况, 业务人员与管理员勾结,导致单位200万元损失，虽然最后查出来，罚款判刑,但是这是事后处理.
3, 并非所有的流程数据都需要加密, 比如请假流程就不需要，但是报销或者其它具有敏感数据的流程就需要了。
4, 被篡改后的数据需要警报，并写入log日志，还要不能被执行下去。
5, 要求每个节点的数据都要加密，整体流程数据也要加密.


处理方案:
--------------------
1, 在流程中增加一个属性 IsMD5 是否要加密. 默认是否, 不加密.
2, 用户信息中包括一个盐值，用于后期的加密运算。
3, 凡是加密过的流程在每个节点表单上增加字段MD5 长度为 char(36) 的字段，这个字段用于存储这个节点数据的MD5值.
4，在NDxxRpt 表中增加字段MD5 用于存储流程数据加密。
5，生成MD5值: 在如下两个步骤中生成MD5值,并存储到相关的物理表中.
   1, 节点发送成功后.
   2, 节点发送失败时.   
6, 生成MD5值的方法.
   1, 把节点表单字段排除有些字段是默认值的随即获取的字段（比如:获取当前时间,当前操作员....），组合成一个大的文本, 然后通过获取审批用户盐值，一起MD5加密.

   2, 加审批用户盐值意义是防止通过彩虹表暴力破解.
7, 检查是否被篡改的步骤.
   1，获得节点与流程数据表的数据, 排除关键性的字段.
   2, 执行MD5加密。
   3，将两者串比较。
8, 在如下情况下检查MD5值是否正确.   
   有涉及到打开节点表单的地方:
   1, 打开待办工作时. 
   2, 通过流程日志打开节点表单时.
   3, 打开抄送工作时.
   4，打开地途工作时.

   有涉及到打开流程数据的地方.
   1, 打开工作轨迹时的流程数据时.
   以上有任何不对地方，都要禁止打开并写入log的文本日志中.
 
11.1.15:为ccflow增加禁用用户立刻生效功能
需求背景:
一个用户被禁用了，就必须立刻生效，这就意味着他不能操作任何事情，也许是这个用户正在处理事情。
实现方式:
    1, 在WF_Emp 表中增加一个字段UseSta  默认为1, 0标识禁用，1启用.
    2, 在 /WF/UC/MyFlow.ascx 的Page_Loag中增加判断，如果被禁用了就立刻停止改用户的使用。
    3, 在web.config 中增加一个配置, 如果没有此配置项，就默认为false.
       <!-- 是否启用检查用户的状态 -->
      <add key="IsEnableCheckUseSta" value="1" />
其它:
   1, 此功能已经发布.
   2, 如果没有必要就不要启用此功能.

11.1.16:关于工作流引擎授权问题的需求变更

各位ccflow爱好者，如果您在使用ccflow的授权功能，请仔细阅读。
新需求点说明:
---------------------
1, 同一个时间点一个人只能授权给一个人。
2，需要按流程的范围授权，或者全部授权。
3, 需要为授权增加一个日期.

4, 被授权人登录后的每一步操作，都要需要记录实际处理人，所以需要在日志中扩充一个列来记录实际执行人。
 
变更内容:
---------------------
1，原来的 WF_Emp 表中的 AuthorIsOK 取消了.

2, 新增加了 AuthorWay  0, 未授权， 1，全部授权，2按指定的流程授权. 
   如果此枚举值，有变化ccflow会另行通知。

3, 新增加了 AuthFlows 字段，用来存储授权的流程编号，流程编号用逗号分开.

4, 新增加了  AuthorToDate 授权到日期, 如果逾期登录会提示出错，但是ccflow不会自动收回授权。

5, 在  NDxxxTrack 表中增加了一个Exer 列，来记录与显示实际执行人。

etc:
   此类文件位于 D:\ccflow\trunk\Components\BP.WF\Port\WFEmp.cs


 
变更对被授权登录的影响:
---------------------
1, 发起,待办,在途,抄送. 在原来授权人的基础上增加了被授权的流程范围过滤.
2, 其它未影响到的未知。

 


8:44 2012/6/17


11.1.17:如何为ccflow工作流引擎增加一个优先级PRI？
对于一条流程的优先级可分为低，中，高三个级别，用这个状态来标识这条流程的紧急程度。(说明:这个紧急程度是可以被自定义的,请打开select * from sys_enum where enumkey=PRI , 如果您要修改CCFlow的默认枚举值，同时也要修改每个枚举值对应的图片,它位于 D:\ccflow\trunk\CCFlow\WF\Img\PRI\ .)
   以以前版本的ccflow中是以节点表单的标志来处理的，为了统一管理现在纳入了整个工程的属性里。

设计与实现:
-----------------
0, 流程的优先级是一个全局属性，如果启用了任何一个流程都要有优先级别。
1, 在开始节点表单中增加一个PRI字段，枚举类型的. 0低，1中，2高 默认为1。 非开始节点表单可以没有PRI字段。
2，如果不需要PRI字段就可以把改字段隐藏了.
3, 在流程注册表中WF_GenerWorkFlow 也增加PRI字段。
4，在待办工作界面里可以按此字段进行分组。
5, 如果流程在中途需要修改流程优先级，就要可以在所在节点表单中改变PRI这个值，一般的情况下PRI是发起人确定的。

6, 如果采用SDK表单的开发模式，需要有参数的方式把PRI的值传递到节点表单里。

7, 如果您要修改CCFlow的默认枚举值，同时也要修改每个枚举值对应的图片,它位于 D:\ccflow\trunk\CCFlow\WF\Img\PRI\ .


配置步骤:
----------------
1, 在web.config 文件中增加 IsEnablePRI 设置 0  不启用， 1 启用。默认不启用。
   
     <!-- 是否为流程增加一个优先级 -->
      <add key="IsEnablePRI" value="1" />

2，执行一次全局的流程体检  操作路径 流程设计器-》系统维护-》系统设置-》功能执行
   ->修复节点表单。


兼容问题:
-----------------
1, 对于老用户来说开始节点没有此字段，在执行流程体检后，ccflow会自动增加上.

2, 为每一个开始节点表单调整一下PRI 字段的位置.

3, 如果您的系统没有对流程进行区分优先级的需求，就不必升级。
 


11.1.18:关于工作流引擎流程轨迹表的效率提高改进内容发布

关于工作流引擎流程轨迹表的效率提高改进内容发布
------------------------------------------------------------
关键字: 工作流引擎 工作流管理系统 CCFlow流程轨迹 wf_track

  什么是流程轨迹表?
  是CCFlow用于存储整个流程运动过程生命周期中的每一步的操作的轨迹数据表, 它存储在 WF_Track 表里.

  为什么要变更?
  1， 访问频繁.
  2,  插入的数据量大而频繁.
  3,  给流程的执行效率带来很大的问题，尤其是流程运行二三年后，更为突出.

  如何进行变更,变更方案的方案是什么?
  1, 创建了一个WF_TrackTemp 表，此表用于临时存储轨迹数据.
  2, 在调度里定期的把WF_TrackTemp数据表的数据copy到WF_Track 同时删除已经copy过去的数据.
  3, 调度放在每天夜晚执行，由 D:\ccflow\trunk\CCFlowServices\bin\Release\CCFlowServices.exe 完成.

  如果分布在两个表里 ccflow如何来完成查看流程的历史轨迹，会不会对历史数据造成影响？
  用union 的方式来完成， 对历史的数据不会造成影响。


  其它:
  1， 流程轨迹分布在两个数据表里，ccflow是按照union 的方式查询的.
  2, 此次的变更不会对历史数据造成影响.
  3, 对说业务量较小，使用时间不长，没有遇到效率问题的用户不必去更新.
  
  更新内容:
  全部.

ccflow.org  13:40 2012/9/25
11.1.19:项目工程类的流程在ccflow中应用与设计说明书

项目工程类的流程在ccflow中应用与设计说明书

说明:
--------------------------------------
1, Prj为项目工程所用的一些扩展应用,项目流程也可以称呼为工程流程，是为了建造一个跨期比较长的工程在每个环节上需要流程控制。


2, 项目流程权限控制比较特殊，比如一个人在a项目中是项目经理，在b项目中是工程师。这类的流程在节点权限控制时会遇到局限在本项目中流转。


3，一个项目会有资料树的概念，每一个有关项目的流程具有一些文档，这些文档会于项目关联。


4，项目流程ccflow在表单设计中有一个约定。每个节点表单中（流程表单除外）都必须有PrjNo,PrjName两个属性.
   在流程设计时必须指明此流程为项目类型的流程。


环境搭建
----------------------------------------
1.  D:\ccflow\ExpandingApplication\Prj\Prj 复制到 D:\ccflow\trunk\CCFlow\ 中去.

2.  在CCFlowwebapplication 中引用 D:\ccflow\ExpandingApplication\Prj\Components\BP.PRJ\BP.PRJ.csproj

3. 在目录: D:\ccflow\trunk\CCFlow\DataUser 下创建一个Prj.Data 目录. 这个目录将会放资料树。  
    D:\ccflow\trunk\CCFlow\WF\DataUser\PrjData\Data 资料树数据．
　　D:\ccflow\trunk\CCFlow\DataUser\PrjData\Templete　资料树模板数据.
 
3. 编译该项目.

创建您的第一个工程项目:
----------------------------------------
1, 在流程设计器中建立一个项目, 该项目的编号为 0001.


2, 为该项目设计项目树模板.
   2.1 创建目录: D:\ccflow\trunk\CCFlow\DataUser\PrjData\Templete\001
   2.2 在以上目录下创建目录模板, 系统中读取文件名.文件里面可以没有任何内容. (为了方便期间您可以把 D:\ccflow\ExpandingApplication\Prj\Templete\*.* copy 里面测试)
       目前只支持一级的资料树.

   2.3 说明:在您上传资料后，系统就会自动的把文件上传到 D:\ccflow\trunk\CCFlow\DataUser\PrjData\Data\001 下面。
 
3. 为该项目设计岗位与人员.设计资料树节点访问规则.

4. 新建一个流程，在流程属性中设置该流程为项目类型的流程.

5. 为该流程的每个节点表单都要增加一个PrjNo,PrjName字段.

6, 在表单上，增加一个超连接 连接地址为 ./Prj/DocTree.aspx?FK_Prj=@PrjNo&FK_Node=当前节点ID. 系统就会打开项目树了.

11.1.20:如何获取ccflow的待办工作列表处理工作到达的自动提醒？
第一种方式：您可以利用ccflow的sdk去获取。
这个方法是 BP.WF.Dev2Interface.DB_GenerEmpWorksOfDataTable(); 这个静态的方法可以返回一个datatable.
第二种方式：您可以直接查询数据库。
          datatable= BP.DA.DBAccess.RunSQLReturnTable("SELECT * FROM WF_EmpWorks WHERE FK_Emp='" + fk_emp + "'  ORDER BY ADT DESC ");

获得返回来的table ,您就可以分析里面的数据进行工作提醒了。

列的详细描述如下:
---------------------------------------------------------
WorkID   - 工作ID
Starter -发起人
StarterName -发起人名称
FK_Flow -流程编号
FlowName -流程名称
FK_Node - 节点
NodeName -停留节点名称。
Title -标题
RDT -记录时间
ADT  -发送时间
SDT - 应该完成日期
FK_Emp  -操作员编号
FK_EmpText  -操作员名称
FID   -流程ID
FK_FlowSort  -流程类别
11.1.21:ccflow工作流引擎中如何在特定的一个步骤，调用起另外一条流程？
需求描述:

    1, 操作员在操作最后一个节点时，点发送按钮，希望结束当前的流程并且调用起来另外一个流程，让它在停留在该流程第一个节点的输入界面上。
 
    2, 操作员在操作最后一个节点时，点发送按钮，希望结束当前的流程并且调用起来另外一个流程，让它在停留在该流程制定的节点的输入界面上，并且让第一个节点的工作保持完成。


需求描述的扩展说明:
    1， 不仅仅是最后一个节点，还可以认为是中间的节点, 也就是说，中间的节点在发送后，吊起特定的流程，并且父流程也要向下运动.

    2, 操作节点是中间点, 发送后，结束当前的流程，并吊起子流程.

 
解决办法:
  
    需要如下两方面的知识:
    1, 父子流程调用.
    2, 节点属性-》基本属性-》发送后转向.
   
    以上两个知识点都在流程设计操作说明书里.

    在发送后转向，直接按照一定的规则转向这个特定的子流程url就可以了。
 
11.1.22:驰骋工作流引擎对节点属性增加属性[子线程类型(对子线程节点有效)]的通知
驰骋工作流引擎对节点属性增加属性[子线程类型(对子线程节点有效)]的通知
--------------------------------------------------------------------------
因为同表单与异表单分合流对流程表单的主键(OID,FID)的确定不同，所以必须ccflow必须分清楚一个子线程节点是同表单子线程还是异表单子线程， 这个识别CCFlow也可以自动完成为了临时解决问题需要用户自己指定它， 不排除在未来升级时去掉该属性 .

    在同表单分合流程中，如果具有流程表单，则以OID 做为流程表单的主键，相反在异表单分合流节点中需要以FID做为流程表单的主键。
    
    以前的版本中没有考虑到此区别，因为在ccflow发展过程中没有遇到或者考虑到同表单的的节点也有绑定流程表单的需求.


    升级后的影响:

    1, ccflow会自动在wf_node表增加一个字段SubThreadType,默认值为0.

    2, 会对以前的同表单分合流造成部分数据影响，原来以FID的，现在修改成了OID做主键了, 请自己手工识别更新它。


特此通知！！！
    

11.1.23:关于发送接口的变更与ccflow的发送后返回的SendReturnObjs对象。
各位ccflow的API开发者：
    根据不同的设备获取发送后的信息需要，现在ccflow的发送接口变更如下。
1，取消了WorkNode 类中的AfterNodeSave 现修改为NodeSend.
2，原来此方法返回的是一个string 串，来表示执行的信息，现在返回一个SendReturnObjs 一个对象。此对象的.ToMsgHtml() 的方法与原来的返回string 对象一致。
3，原来在BP.WF.Dev2Interface中的Node_Send 方法现在都返回了SendReturnObjs对象，如果您要想获取原来发送后的信息就调用ToMsgHtml()方法。如果您想把信息输出到其它的设备上可以调用ToMsgText()方法。比如您要想把发送后的信息放到手机上，或者silverlight 程序上，系统就无法解析html中的链接信息。
4，对于想用新版本的用用户来说，您只是做少量的代码修改就可以了。
比如: 原来的 
string nodeSendMsg=BP.WF.Dev2Interface.Node_SendWork(‘001’,203,null);
现在修改成:
string nodeSendMsg=BP.WF.Dev2Interface.Node_SendWork(‘001’,203,null). ToMsgOfHtml ();
就可以了。

关于ccflow的SendReturnObjs对象：
此类位于: D:\ccflow\trunk\Components\BP.WF\WF\5.0\SendReturnObj.cs 
此对象是调用ccflow的API发送接口返回来的一个发送结果对象，此对象是从集合类上继承下来的，里面存储了发送过程中的各种信息，每一种信息都有一条标识。这种标识是恒定不变的，api的开发者在获取这个发送后返回对象后，就可以获取发送过程中产生的各种新信息，比如到达了那一个节点，下一步的接受人是谁，是否发送成功。
一条消息有4个属性：
消息标识: MsgFlag ，
消息类型：HisSendReturnMsgType    Info消息，SystemInfo系统消息.
文本消息:MsgOfText  
Html消息:MsgOfHtml  此种消息可以输出超链接。

此外，此对象也有助于开发者判断错误。

驰骋工作流引擎特此通知!!

              

11.1.24:如何让ccflow实现邮寄模式的工作流程设计？

邮寄流程模式的定义:
    现用形象的实例说明，在一个小区里有一个邮箱，小区的居民都向这个邮箱由投递要发送的邮件(每个人可以看做
一个子线程), 邮寄员定期的或者不定期的(自动或者手动)来取出这些信件，交给邮局，然后邮局就开始执行下一步的
送达工作.

    我们知道ccflow的节点类型有 普通节点、分流点、合流点、分合流点、子线程点。 如果出现分合流的情况，必
须有一个分流点在前。

    上面所描述的流程模式目前ccflow是不支持的，因为ccflow每启动一个流程必须首先分配一个WorkID, 如何使用
变通的办法来解决这个问题？请按如下步骤去做。

    1，建立一个邮件表， 存放社区成员的投递信息，让其每个投递(也就是每个子线程)就产生一条数据.
       这个数据采集的界面自己去开发。

    2, 建立一个流程，参考流程设计器操作手册 中的  3.9.3章节 如何设置流程的自动发起?

 
   解决思路: 让子线程单独在流程之外处理。
11.1.25:ccflow工作流引擎已如下方式完成对流程的结束大总结
-----------------------------------------------------

1, 正常完成:
   流程运行到最后的一个环节.

2, 非正常结束:
   流程运行到指定的节点，满足的指定的流程结束条件，自动结束流程. 这种模式需要在节点的流程完成条件里设置。

3, 强制结束:
   流程运行到特定的节点后，因当前操作员的需要强制删除该流程. CCFlow为我们提供了结束流程的功能按钮.


4，以删除的方式结束流程:

    谈起这种模式首先要掌握ccflow的删除规则:


    这种模式CCFlow有相应的api 与节点功能按钮，可以在节点属性按钮部分的流程删除规则，以删除的模式结束流程有如下几种规则。

    @0=不能删除@1=逻辑删除@2=记录日志方式删除@3=彻底删除@4=让用户决定删除方式

    @0=不能删除: 该流程不允许用户删除.   
    @1=逻辑删除：仅仅做上删除标记, 数据仍然在节点表单与流程报表里面.
    @2=记录日志方式删除 : 删除节点表数据，流程报表数据，并记录到 wf_workflowDeleteLog 表里作备案.
    @3=彻底删除 : 彻底清除该流程的所有数据.
    @4=让用户决定删除方式 : 显示出对话框，让用户选择上面的删除方式.


说明:

   以 1,2,3 模式与 逻辑删除删除 四种情况下结束的流程，可以会滚， 其他模式结束的流程就不能会滚。


11.1.26:单表单与多表单应用场景需求\设计\实现\配置\应用 
关键字： CCFlow 单表单 多表单 节点表单 流程表单
需求背景:
在工作流程引擎中表单的使用情况分为四种模式, 第一种、只有节点表单，第二种、全部为流程表单的多表单，第三种、只有一个流程表单，第四种、节点表单与流程表单混合情况。
我们以证书申报流程为例，要完成证书申报假设需要有申请表单、审批表单和证书表单等不同的表单，节点表单已不能满足业务需要，所以我们采用绑定流程表单来满足需求。
如图1：

如图2：


这里仅仅研究后三种模式，对于只有节点表单的模式请参考其它章节。

应用背景与需求：
1．证书申报需要经过的步骤为申报案件、受理案件、科长审批和发证四个步骤。
2．申报案件只能看到申请表单，有编辑权限。
3．受理案件需要看到申请表单，并且只有查看权限；同时也要看到审批表可以编辑。
4．科长审批同受理案件权限相同
5．发证环节包括申请表单、审批表单、证书表单和证书领用登记表单。
6．表单内容修改，有标签页的自动添加标记“*”。
7．在切换表单标签页时，原表单修改内容自动保存。
8．点击【发送】当前表单修改内容自动保存。
ccflow的设计:
1.控件事件注册，表单初始时为每个控件添加Change事件，当表单内容修改后执行Change事件，在标签页内容后添加“*”号标记内容已修改。
2.标签页事件，为标签页添加失去焦点事件，当焦点失去时，判断标签页的最后的字符是否为“*”，如果为True执行表单保存事件，把原标签页内的表单数据保存，同时把最后的“*”符号去掉。
3.发送检测，在发送时获取当前打开的标签页，检查标签页内容最后的字符是否为“*”，如果为True执行表单保存事件，然后进行发送。


ccflow的实现、配置:
     现在以一个demo流程事例来说明如何配置单表单与多表单:


第一步：在申报案件节点属性里配置节点表单禁用：









第二步：对申报案件节点进行绑定流程表单:


第三步：在流程表单绑定中，选择需要绑定的表单，然后点击保存：



第四步：对绑定的流程表单显示方式和权限进行设置:

第五步：案件受理和科长审批节点设置同上:
第六步：发证节点设置:
发证节点需要有节点表单和流程表单
1.配置节点表单，在节点属性里设置。

2.绑定流程表单参考以上步骤。

ccflow的应用:
	第一步发起流程：

	第二步填写内容：
填写后我们发现标签显示了“*”号，说明表单内容被修改。


11.1.27:关于工作流引擎工作质量考核
需求\设计\实现\配置\应用

关键字： CCFlow 工作质量考核 时效考核
需求背景:
我们把在工作流程引擎中的考核分为两种模式，一种是时效考核、另外一种是质量考核。
时效考核就是对用户的操作进行时间点的记录，然后按照一定的规则进行计算出来该人员提前、超时、逾期完成工作的情况进行量化的评分，这种考核模式完全依靠计算机来自动准确无误的完成。应用此模式能够对工作效率进行完整的监督评价、也可以进行对数据分析、及时地调整岗位、及时地抽调人员、让单位的人员布局更加合理。
工作质量考核就是对相关人员对当前参与的以前人员的工作的质量（做的好坏、认真、符合要求）进行工作质量评价，这种考核模式需要人员主观的认定、检查、评价、评估。
这里仅仅研究工作质量考核，对于时效考核清参考其它的章节。
工作质量考核的原则与需求：
1，工作质量考核首先是一个后面的工作节点考核前一个工作节点、不能跳跃考核其他的节点。
2，我们把考核人对应的节点叫做考核节点、被考核人考核的节点叫被考核点。
3，根据上述的结论、所以考核节点与被考核节点是相联结的、并且考核节点在后。
4，工作质量考核需要在4个字段的输入： 被考核人的编号、被考核人名称、被考核人得分、评分说明。
5，根据节点的运行类型不同，如下两个组合的考核点才有效。
        a 被考核点是普通节点，考核点是普通节点
        b 被考核点是普通节点，考核点是分流点节点
    C 被考核点是子线程节点，考核点是合流点节点
        d 被考核点是合流节点，考核点是普通节点
    6，分析以上的组合类型得出如下两种考核模式:
       考核点的数据输入在主表上(a,b,d模式)，考核点的数据输入在从表上(c模式)。
7，如果流程撤销发送，该节点上的质量考核数据要删除，退回则没有影响。
8，如果流程被物理删除，此流程上所有的质量考核数据都要根据workid删除。
        
Ccflow的设计:
    CCFlow创建了一个表WF_CHEval，来存储这些质量考核数据、因为涉及到质量考核各个单位的应用就很难抽象，所以CCFlow目前还没有对此表的数据展现、利用进行更高级的挖掘与利用，如何利用此表数据进行为单位服务是二次开发的事情，ccflow仅仅负责把数据的输入填充到该表里。
    此表的结构如下:
序号	描述	属性	物理字段	数据类型	关系类型	长度	对应	默认值
1	MyPK	MyPK	MyPK	字符(varchar)	PK	100	无	
2	标题	Title	Title	字符(varchar)	Normal	500	无	
3	流程编号	FK_Flow	FK_Flow	字符(varchar)	Normal	7	无	
4	流程名称	FlowName	FlowName	字符(varchar)	Normal	100	无	
5	工作ID	WorkID	WorkID	整型(int)	Normal	无	无	0
6	评价节点	FK_Node	FK_Node	整型(int)	Normal	无	无	0
7	节点名称	NodeName	NodeName	字符(varchar)	Normal	100	无	
8	评价人	Rec	Rec	字符(varchar)	Normal	50	无	
9	评价人名称	RecName	RecName	字符(varchar)	Normal	50	无	
10	评价日期	RDT	RDT	日期时间varchar	Normal	50	无	
11	被考核的人员编号	EvalEmpNo	EvalEmpNo	字符(varchar)	Normal	50	无	
12	被考核的人员名称	EvalEmpName	EvalEmpName	字符(varchar)	Normal	50	无	
13	评价分值	EvalCent	EvalCent	字符(varchar)	Normal	20	无	
14	评价内容	EvalNote	EvalNote	字符(varchar)	Normal	20	无	
15	部门	FK_Dept	FK_Dept	字符(varchar)	Normal	50	无	
16	部门名称	DeptName	DeptName	字符(varchar)	Normal	100	无	
17	年月	FK_NY	FK_NY	字符(varchar)	Normal	7	无	


Ccflow的实现、配置:
     现在以一个demo流程事例来说明如何配置质量考核:


第一步：把考核节点在节点属性里配置：


第二步：在合流节点的明细表汇总表里增加系统工作质量考核字段:
建立一个明细表后，插入列组：

插入后效果：




第三步：在最后一个节点上设置质量考核的字段，并在节点属性里标记该节点是质量考核节点。
新建字段分组：

选择后系统就会自动增加如下4个质量考核数据采集字段，其中被评估人员编号与名称都是只读的，流程在运转过程中因为，您已经标记了该节点是质量考核节点所以ccflow就会把上一个节点操作人员的信息放在这里。

当您发送给此节点后，ccflow就会想WF_CHEval 表里插入一条数据, 如果您撤销了发送，此数据将会被删除，如果流程物理删除则会根据workid删除。

第四步：测试并运行流程
     这里只看第3，4两个考核点。



最后节点的工作质量考核数据采集


第4步骤：查看质量考核数据知否被正确的写入WF_CHEval 表。


质量考核数据与实效考核数据时做好考核系统的基础。


   

11.1.28:为什么驰骋工作流引擎提倡用事件来处理完整性检查业务的完整性？

为什么驰骋工作流引擎提倡用事件来处理完整性检查业务的完整性？
关键字: 驰骋工作流引擎 表单引擎 表单提交安全性检查
说明:
    我们知道，表单提交前的安全性检查是很有必要的，很多的开发者首先要考虑的是javascript检查，就是在发送的按钮里写一个事件,用这个事件来执行检查用户的输入是否合法。
    在这里ccflow要提倡的这种检查放在事件里进行，有如下原因。
    1，事件里容易表达业务逻辑。
    2，事件里支持多种表单的检查，目前ccflow提供了aspx表单的解析执行器，正在完善着slilver的表单解析执行性，与正在开发的android表单解析执行器。 所以你在编写js的脚本在这些设备下不能很好的应用。
    基于以上两个原因，所以提倡你使用事件做安全性检查，熟练的使用ccflow的事件是你在驰骋工作流引擎扩展开发的基础。

11.2:流程类

11.2.1:驰骋工作流引擎的共享任务，应用背景，设置，设计，sdk接口
　  在以前的版本中，如果多人处理一个工作，ccflow 按照强办处理，比如:　ａ　发送到　ｂ　，　在Ｂ　点如果Ｎ人处理（Ｎ＞＝２），其中的一个人处理完成后，其他的人就不能看到了，如果多个人同时打开了，一个人发送了，另外的一个人在执行发送就会提示发送错误。
　　以上的应用场景具有一定的局限性，如果处理得工作人员有多个，容易出现工作交叉处理的情况，为此ccflow启用了任务池的概念。
　　关于对ccflow任务池的描述：
　　１，在流程属性与全局配置设置了启动任务池的状态下，如果一个节点遇到多个人处理，这个任务就放在了任务池里，只有参与处理的人人员才能看得到。
　　２，工作人员在处理该工作之前需要申请，放到自己的代办里，一人申请之后，其他人就不能申请了，多个人同时申请第一个人申请的先得到。
　　３，申请之后，任务池里就不出现在条工作而是进入了被申请人的待办里。
　　４，如果申请人处理不了这件工作，他可以把该工作放入任务池中，放入任务池的工作可以被其他的Ｎ个人可以看到。
　　５，不管取回与放入，都需要写入流程日志。
　　任务池的功能启用：
　　１，任务池功能有两个地方配置，web.config , 与流程属性，属性名称都是：　IsEnableTaskPool　是否启用任务池。
　　２，ｗｅｂ．ｃｏｎｆｉｇ　中的配置，是用来说明全局是否启用任务池？如果全局启用了任务池，流程属性里的　IsEnableTaskPool　设置才有效。
　　３，如果全局启用了任务池，但是个别的流程不使用任务池，就在流程属性里单独配置它，这样既可以解决有一些流程需要启用任务池，有一些流程不需要任务池的需要。
　　任务池的设计：　　
　　１，在流程引擎控制表 WF_GenerWorkFlow 中增加了如下字段:
　　　　 TaskSta,　枚举类型， 0=不启用，1=共享，2=被申请。
　　　　 TodoEmpsNum，ｉｎｔ类型，处理人员数量，当前节点工作有多少人待办，如果此值大于等于２，讨论共享任务才有意义。
         TodoEmps varchar(500) 待办人员,格式为　处理人员编号，处理人员名称；　比如：guobaogeng,郭宝庚;fuhui,福惠;　　　　　　

　　２，在流程引擎控制表的人员列表中　WF_GenerWorkerList 中对于IsEnable字段,进行扩充了，如果等于　-1=任务池禁用，０＝分配工作被屏蔽，１＝正常。　
　　３，增加了一个功能界面　/WF/TaskPoolSmaller.aspx 次功能界面是有在任务池启用才能被使用。
　　４，在流程属性里增加一个字段　IsEnableTaskPool 是否启用任务池？　此字段用来控制该流程是否启用任务池。

　　任务池的ＳＤＫ接口：

　　１，获得共享任务：　DB_TaskPool

　　２，获得共享任务中我的待办：DB_TaskPoolOfMy

　　３，从共享任务中取回：Node_TaskPoolTakebackOne

　　４，把取回的共享任务放入任务池：　Node_TaskPoolPutOne
11.2.2:重新发布关于ccflow工作流引擎的流程变更处理方案与对策.
很多的朋友都问这个问题，为了方便解决此疑问 
 面对以上的变化,ccflow采取的应对方案如下. 
-------------------------------- 
 1,增加节点. 
    RE:解决方案:对流程没有影响. 
    1.对原来与现有的流程没有什么影响，历史的工作报告还能打开. 
       流程轨迹图可能会出现不连续的情况,但是不影响查看. 
    2,在途工作会按照新的设计去运行. 
 
 2,减少节点.  
   影响范围: 
    1,历史数据会不能正常打开，被删除的节点数据反映不出来. 
    2,历史轨迹图不能被正确的显示. 
    3,在途工作会出现错误. 
   RE:解决方案. 
   在原来的基础上改造:
 
       1,如果历史数据不多，不是很重要.可以考虑,在原来基础上修改.
 
       2,采用节点的生命周期的模式处理.将要禁用的节点.也就是说节点不删除,而是改变它的生命周期.让其达到不可用的目的.
 


   废止当前流程,新建新的流程发布:
 
      1,复制当前的流程，做为新的流程发布.
 
      2,禁用当前流程.
 
   建议采取后者方案.  
 
 3,节点工作人员发生变化.
 
     RE:对流程运行没有影响，对历史数据没有影响.
 
 4,表单内容增加.
 
     RE:对流程运行没有影响，对历史数据没有影响.
 
  5,表单内容减少.
 
     RE:把减少的字段隐藏起来.  对流程运行没有影响，对历史数据没有影响.
 
 6,方向条件变化.
 
     RE:对流程运行没有影响，对历史数据没有影响.

11.2.3:关于:/WF/FlowFormTree/FlowFormTreeEdit.aspx 功能界面使用说明
     关于:/WF/FlowFormTree/FlowFormTreeEdit.aspx 功能界面使用说明
     此页面是功能调用页面，它需要两个参数. FK_Flow,WorkID.
     是用来解决流程表单树的查看与编辑，他对应的是流程编号而非节点编号.
     主要应用到如下场景:
     1, 需要查看流程信息，而非指定特定的节点。
     2，需要查看流程信息，并且可以编辑表单信息，应用于数据采集，即时该流程已经走完。
     3, 在该功能工具栏上，仅具有， 保存，轨迹，关闭三个按钮。
     
     相关：
     1, 正常流程节点表单树的信息绑定，实在节点属性，节点表单中设置。
     2, 节点绑定的表单在节点属性设置. 流程绑定的表单在流程属性里设置.
     3, 节点绑定流程表单的功能是页面是 FlowFormTreeView.aspx 需要的参数是 FK_Flow,WorkID,FK_Node,FID
11.2.4:在ccflow的sdk开发时注意登录的问题

如果您是采用cs开发ccflow应用程序，在您使用CS的Form封装IE控件时，需要注意的问题是，在CS里面的IE，不能在打开新的IE,否则就会出现session丢失的情况，解决的办法就是让IE在同一个界面完成。
比如： CS 程序打开了一个cs的from 的IE的窗口A, A这个窗口不能弹出IE窗口B, 如果要处理B，就需要在CS放入from转入B。


11.3:表单类
请参考表单设计手册


=============OVER=============
