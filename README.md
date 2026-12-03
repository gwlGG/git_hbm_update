请按照 https://github.com/rtl-workflow/rtl_doc_agent 的 README 中的提示，为我安装这个插件，并检查命令、
agent 和 skill 是否加载成功



https://125.67.215.202:9443
IP：125.67.215.202
端口：9443


VPN账号	VPN初始密码	服务器IP      	服务器账号	服务器初始密码
x0_user19	GK}~7:f7	10.0.2.243:19	localuser19	pass1234
SVN密码
85lMT6wn


jame:
mld_ext_guo：ArNEK8SK5l


这个目录下面的markdown文档是测试序列的指令说明，txt文档是每个测试序列需要写入指令ram的指令，你那边BT测一下PTE产生的序列是否符合预期。

PPD: min 4nCK; RREFD：16ns+3nCK； RFCpb: original RFCpb+8ns+3nCK； REFPBPDE: 16+3nCK； refPB->SRE: max original RFCpb+8ns+3nCK

PTE内部
1. 3种模式 纯软 半硬（纯硬 还没做）
2. 所有单个命令翻译正确
3. core timing AC timing要求（有哪些，是否符合预期，调整范围）
4. 所有算法都能实现（march C 命令序列都能）
5. 取反，重映射
6. 状态机跳转路径覆盖

MBIST_CTRL
1. PC复制
2. 错误丢弃
3. MUX

CIB基本读写/告警上报

MBIST_GEN对着文档测（包含STAT）
激励条件/期望/pass条件




HOST端协议处理需求					
	协议处理				疑问？
		FS.DP.HOST.CMD.001	支持命令校验	"1、支持对HOST PHY过来的命令进行合法性校验（parity,真值表合法命令，时序，状态跳转合法性，地址范围）
2、校验错误后怎么处理？丢弃 or 不处理"	"1、合法性校验，校验什么东西（不合法的）
2、是否需要时序校验
3、地址范围的合法性范围校验（3Gb）"
		FS.DP.HOST.RA.001 	支持RA命令处理	支持接收识别来自的HBM3E PHY的行命令,包括ACT、PREpb、PREab、REFpb、REFab、RFMab、PDE、SRE、PDX/SRX、RNOP	
		FS.DP.HOST.CA.001 	支持CA命令处理	支持接收识别来自的HBM3E PHY的列命令,包括RD、WR、RDA、WRA、MRS、CNOP	
		FS.DP.HOST.MR.002	维护一组虚拟MR寄存器	维护一组虚拟MR寄存器	
		FS.DP.HOST.FSM.002	支持完整的命令事务状态机	"1、支持完整的命令状态机及相应的状态管理；
2、给桥接模块透传命令事务
3、给HOST PHY 返回命令响应"	"维护 bank 状态机？
bank 间/测试模式等 状态，协议里无要求，应该怎么跳转，还是不管？"
桥接模块处理需求					
		FS.DP.BRIDGE.RA.001	行命令分发需求	"1、支持将行命令分发给TSV CH0_PC01和TSV CH1_PC01的行命令译码模块
2、支持将地址信息RA[14]用做选择TSV CH0 或TSV CH1的数据；
或者需要将RA[14]复用为列地址，CA取1bit用做选择TSV CH
3、支持将PDE和SRE命令直接透传给TSV接口"	"1、地址映射规则
HBM3E  16*通道6Gb pc3Gb RA[12:0]CA[4:0]{SID[1:0],BA[3:0]}SID == 11无效
HBM4   32*通道3Gb pc1.5Gb RA[13:0]CA[4:0]{,BA[3:0]}RA[13:12] == 11无效"
		FS.DP.BRIDGE.CA.001	列命令分发需求	支持将列命令分发给TSV CH0_PC01和TSV CH1_PC01对应的列命令译码模块	
		FS.DP.BRIDGE.DATA.001	写数据分发需求	支持将写数据分发给两路TSV CH	
		FS.DP.BRIDGE.DATA.002	读数据收集需求	支持将两路TSV CH的读数据进行调度返回	"1、TSV PHY发起RD后，返回延时是否固定？是否存在BASE_PHY发起两次读操作，分发到TSV_PHY两个通道，两个通道返回数据延时差异过大(是否存在？)，如果存在，怎么保证访问返回数据是顺序的
"
		FS.DP.BRIDGE.DATA.003	缓存队列需求	"1、为目标0/1分别维护Command FIFO/Data FIFO/Outstanding表
2、 FIFO 容量支持 Host 不反压条件最坏情况"	"1、FIFO的位置放在本模块，还是TSV_PP；
2、FIFO是否完成CDC功能？
3、outstanding 是啥意思"
		FS.DP.BRIDGE.BW.004	HOST侧与DRAM侧带宽比	"1、HOST带宽/DRAM侧带宽支持1:1.5~1:2
2、要求支持满足桥接时延<xxns情况下"	
		FS.DP.BRIDGE.DATA.004	RL双向latency路径延迟规格	RL双向路径延迟<5ns	
DRAM端协议处理需求					
		FS.DP.DRAM.CMD.001	支持命令完整性校验	1、支持对桥接模块分发过来的命令进行合法性校验	"1、CA/RA命令真值表校验
2、地址范围校验
3、on-die ecc处理？
4、命令时序校验，如ACT之间时序是否满足TRCD？
5、错误后继动作?
6、协议状态约束  比如BANK必须在IDLE状态才能ACT"
		FS.DP.DRAM.RA.001	支持行命令执行	1、支持执行来自桥接模块的行命令,包括ACT、PREpb、PREab、REFpb、REFab、RFMab、PDE、SRE、PDX/SRX、RNOP	"1、命令是否优先级，比如PREpb等命令提前ACT命令？按优先级调度后是否和HOST控制预期不一致？
2、控制FIFO读侧时序，需要满足协议命令AC时序要求"
		FS.DP.DRAM.CA.001	支持列命令执行	1、支持执行来自桥接模块的列命令,包括RD、WR、RDA、WRA、MRS、CNOP	
		FS.DP.DRAM.FSM.001	支持完整TSV侧命令事务状态机	"1、支持完整的命令状态机及相应的状态管理；
2、给TSV PHY 发出相应的操作时序；
3、给桥接模块返回命令响应"	"1、基于每个BANK维护一套状态机(3.3)？
2、状态机控制输出接口时序；还是BANK的状态？"
		FS.DP.DRAM.DATA.001	数据接口时序	支持根据读写时序输出数据的读写使能及IO输入输出使能	
		FS.DP.DRAM.DFRM.001	支持DRFM处理	支持DRFM处理	是DRFM(Directed Refresh Management)? 还是其他功能




支持命令校验
支持RA命令处理
支持CA命令处理
维护一组虚拟MR寄存器
支持完整的命令事务状态机

行命令分发需求
列命令分发需求
写数据分发需求
读数据收集需求
缓存队列需求
HOST侧与DRAM侧带宽比
RL双向latency路径延迟规格

支持命令完整性校验
支持行命令执行
支持列命令执行
支持完整TSV侧命令事务状态机
数据接口时序
支持DRFM处理
