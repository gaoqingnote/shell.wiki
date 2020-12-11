### grep 用于查找文件里符合条件的字符串  grep 更适合单纯的查找或匹配文本

curl -s http://www.baidu.com/s?wd=mps | grep "结果约"     -s去掉打印的统计信息

curl -s http://www.baidu.com/s?wd=mps | grep -o "结果约[0-9,]*"

curl -s http://www.baidu.com/s?wd=ip | grep "我的ip地址"



###  | 管道 

将管道前面的内容作为输入给管道后的指令

### awk 

AWK 是一种处理文本文件的语言，是一个强大的文本分析工具，据可以来自标准输入(stdin)、一个或多个文件，或其它命令的输出。它支持用户自定义函数和动态正则表达式等先进功能，是linux/unix下的一个强大编程工具

awk 更适合格式化文本，对文本进行较复杂格式处理

-F参数会将数据分隔为多个域，$0代表域名

echo "123|456|789" | awk -F '|' '{print $0}'

echo "123+456_789" | awk -F '+|_' '{print $1}'

last -n 5 | awk '{print $1}'

awk -F ':' '{print $7}' passwd     cat passwd | awk -F ':' '{print $1,$7}'（逗号表示空格）

cat passwd | awk -F ':' '{print $2"\t"$3}'  （\t表示制表符，打印出来类似excel表格）

curl -s http://www.baidu.com/s?wd=mps | grep -o "结果约[0-9,]*" | awk -F '个|约' '{print $1}'

curl -s http://www.baidu.com/s?wd=mps | grep -o "结果约[0-9,]*" | awk -F '个|约' '{print $2}'
BEGIN 模式指定了处理文本之前需要执行的操作：END 模式指定了处理完所有行之后所需要执行的操作。

cat passwd |awk -F ':' 'BEGIN{count=0}{name[count]=$1;count++}END{for(i=0;i<NR;i++)print i,name[i]}'

a=`curl -s https://testerhome.com/topics|grep -o 'href="/topics/[0-9]*"' |awk -F '/|"' '{print $4}'`; echo $a

a=`curl -s https://testerhome.com/topics|grep -o 'href="/topics/[0-9]*"' |awk -F '/|"' '{print $4}'`; for id in $a;do url='https://testerhome.com/topics/'$id;zan=`curl -s $url |grep -o -m1 '<span>[0-9]*' |awk -F '>' '{print $2}'`;echo $zan;done



a=`curl -s https://testerhome.com/topics|grep -o 'href="/topics/[0-9]*"' |awk -F '/|"' '{print $4}'`; for id in $a;do url='https://testerhome.com/topics/'$id;zan=`curl -s $url |grep -o -m1 '<span>[0-9]*' |awk -F '>' '{print $2}'`;if [ -n "$zan" ];then echo $url '点赞人数：' $zan; else echo $url "点赞人数：" 0;fi;done | awk -F '/' '{print $NF}'






### sed 

更适合编辑匹配到的文本