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
