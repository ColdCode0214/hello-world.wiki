
问题描述：
	1. windowbuilder已安装成功
	2. 新建JFrame后能自动生成代码，且生成的代码和其他同学生成的相同
	3. 但点击切换至"Design"界面时界面是空白的，没有任何组件
	4. 运行这个文件可以正常出现代码中的图形界面
	
	
	
	
	
尝试解决过程
	1. 检查新建的project是不是选的1.8
	2. 检查Java安装是否成功（能运行上述自动生成的代码，也能运行普通的hello world说明Java安装没问题）
	3. 怀疑是版本匹配问题，更换低版本eclipse安装，仍不起作用，现象同上


解决方案：修改安装路径下的eclipse.ini文件，在文档末尾加上“--illegal-access=permit”，详细步骤如下
方法一：直接进入文件夹找到这个文件

方法二：使用命令行打开
	1. 进入eclipse安装的文件夹
	2. 
	3. 调出window powershell
	4. 
	
	5. 
	6. 打开eclipse.ini文件（命令：notepad .\eclipse.ini）
	7. 
	
	8. 

（以上是找到eclipse.ini文件的两种方法，下面的步骤是通用的）
	1. 在文件最后加上“--illegal-access=permit”，保存
	2. 
	3. 重新启动eclipse和对应project的文件，切换至"Design"页面，会稍微加载一会，之后可正常出现组件
	4. 



