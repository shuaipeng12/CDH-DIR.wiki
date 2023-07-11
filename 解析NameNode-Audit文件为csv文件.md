# 脚本

```
#!/bin/bash
# Created By shuaipeng@macrointel.cn
# Created date: 2022/12/9

#脚本参数提示
if test $# -ne 3
then
        echo USAGE: sh ./AnalyceAudit.sh [logPath] [outPath] [Nproc]
	echo logPath: hdfs的audit日志源文件路径
	echo outPath: 解析后的csv文件输出路径
	echo Nproc: 脚本最大进程数
        echo EXAMPLE: sh ./AnalyceAudit.sh /root/namenodeAudit/hdfs-audit.log /root/namenodeAudit/hdfs-audit.csv 10
        exit 0;
fi


Nproc=$3 #最大并发进程数

function PushQue { #将PID值追加到队列中
	Que="$Que $1"
	Nrun=$(($Nrun+1))
}

function GenQue { #更新队列信息，先清空队列信息，然后检索生成新的队列信息
	OldQue=$Que
	Que=""; Nrun=0
	for PID in $OldQue; do
		if [[ -d /proc/$PID ]]; then
			PushQue $PID
		fi
	done
}

function ChkQue { #检查队列信息，如果有已经结束了的进程的PID，那么更新队列信息
	OldQue=$Que
	for PID in $OldQue; do
		if [[ ! -d /proc/$PID ]]; then
			GenQue; break
		fi
	done
}

logPath=$1
outPath=$2

#修改循环默认的分隔符为换行符
IFS_old=$IFS
IFS=$'\n'

#循环获取每一行的每一部分，使用逗号拼接并写入到csv格式的文件中
for line in `cat $logPath`
do
        date=`echo $line|awk '{print $1}'`
	datetime=`echo $line|awk '{print $2}'`
        logLevel=`echo $line|cut -f 3 -d ' '`
        state=`echo $line|awk '{print $4,$5}'`
        userAndAuth=`echo $line|awk '{print $6,$7}'`
        ip=`echo $line|awk '{print $8}'`
        cmd=`echo $line|awk '{print $9}'`
        src=`echo $line|awk '{print $10}'`
        dst=`echo $line|awk '{print $11}'`
        perm=`echo $line|awk '{print $12}'`
        proto=`echo $line|awk '{print $13}'`
        callerContext=`echo $line|awk '{print $14}'`


        if [ -z "$callerContext" ]
        then
                echo -e "$date,$datetime,$logLevel,$state,$userAndAuth,$ip,$cmd,$src,$dst,$perm,$proto" >> $outPath
        else
                echo -e "$date,$datetime,$logLevel,$state,$userAndAuth,$ip,$cmd,$src,$dst,$perm,$proto,$callerContext" >> $outPath
        fi
	
	sleep 1 &
	PID=$!
	PushQue $PID
        while [[ $Nrun -ge $Nproc ]]; do # 如果Nrun大于Nproc，就一直ChkQue
                ChkQue
                sleep 0.1
        done

done

wait
echo -e "time-consuming: $SECONDS seconds" #显示脚本执行耗时
IFS=$IFS_old #将循环分隔符修改回默认的
```

# 并发执行原理
串行执行循环时，脚本中每一次循环对应的子进程都是脚本执行所处shell的前台进程，同一时间一个shell只能有一个前台进程，要做到并行执行多个进程，意味着脚本中的循环要放到执行环境shell的后台，作为后台进程去执行。

## 使用模拟队列来控制进程数量
一个方法是以for循环的子进程PID做为队列元素，模拟一个限定最大进程数的队列（只是一个长度固定的数组，并不是真实的队列）。队列的初始长度为0，循环每创建一个进程，就让队列长度+1。当队列长度到达设置的并发进程限制数之后，每隔一段时间检查队列，如果队列长度还是等于限制值，那么不做操作，继续轮询；如果检测到有并发进程执行结束了，那么队列长度-1，轮询检测到队列长度小于限制值后，会启动下一个待执行的进程，直至所有等待执行的并发进程全部执行完。

## 脚本并发执行参考连接
[linux shell 多线程执行程序_少奶奶的猪的博客-CSDN博客_linux shell 多线程](https://blog.csdn.net/qq_41551450/article/details/92803829)