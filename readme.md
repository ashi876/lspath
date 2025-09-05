lspath - win平台的PATH环境变量内的exe和bat搜索工具

功能： 快速搜索和显示PATH环境变量中的可执行文件

参数说明

	-l, -level int    搜索层级深度 (默认: 1)
	-sort             按字母顺序排序并只显示文件名（自动去重）
	-sys              只显示系统程序目录
	-all              显示所有程序（用户+系统）
	-path             显示完整路径排序（自动去重）
	-h, -help         显示帮助信息
	
基本用法

	lspath                 # 默认显示（用户程序，层级1）
	lspath -sys            # 只显示系统程序
	lspath -all            # 显示所有程序（用户+系统）
	lspath -path           # 显示完整路径（自动排序去重）
	lspath -l 2            # 层级2，显示目录结构
	lspath -l 2 -sort      # 层级2，只排序显示文件名
	lspath -l 2 -path      # 层级2，排序显示完整路径
	lspath -all -sort      # 排序显示所有程序名

特性

    ✅ 智能跳过系统目录（默认模式）
    ✅ 支持多层级递归搜索
    ✅ 自动排序和去重
    ✅ 区分.exe和.bat文件
    ✅ 支持完整路径显示
    ✅ 权限错误处理

注意事项

    默认跳过Windows/Program Files等系统目录
    -path参数自动启用排序和去重功能
    需要读取目录权限，可能遇到权限错误

作者: b站_碎辰a