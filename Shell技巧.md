# Shell技巧

* [取得后台进程返回值](#取得后台进程返回值)

* [取得进程PID](#取得进程PID)

* [后台多进程](#后台多进程)

***

## 取得后台进程返回值

1. jobs -p #取得后台进程pid
2. wait $pid #等待后台进程结束
3. $? #取得后台进程返回值

https://blog.csdn.net/wangxin6722513/article/details/44080313

***

## 取得进程PID

### 交互式 Bash Shell 获取进程 pid

    典型的通过 grep 获取 pid 的方法为（这里添加 -v grep是为了避免匹配到 grep 进程）
    # ps -ef | grep "name" | grep -v grep | awk '{print $2}'

    不使用 grep（这里名称首字母加[]的目的是为了避免匹配到 awk 自身的进程）
    # ps -ef | awk '/[n]ame/{print $2}'

    如果只使用 x 参数的话则 pid 应该位于第一位
    # ps x | awk '/[n]ame/{print $1}'

    最简单的方法是使用 pgrep
    # pgrep -f name

    如果需要查找到 pid 之后 kill 掉该进程，还可以使用 pkill
    pkill -f name

    如果是可执行程序的话，可以直接使用 pidof
    # pidof name

### Bash Shell 脚本获取进程 pid

    根据进程名获取进程pid会出现多个结果，需要进一步明确查找条件。
    如果要查找的是Java程序，就可以通过Java的关键字进行匹配。

    获取Shell脚本自身进程pid涉及两个指令：
    1. $$ ：当前 Shell 进程的 pid
    2. $! ：上一个后台进程的 pid 可以使用这两个指令来获取相应的进程 pid

### 查看指定进程是否存在

    在获取到 pid 之后，还可以根据 pid 查看对应的进程是否存在（运行），这个方法也可以用于 kill 指定的进程。
    if ps -p $PID > /dev/null
    then
      echo "$PID is running"
      # Do something knowing the pid exists, i.e. the process with $PID is running
    fi

http://weyo.me/pages/techs/linux-get-pid/

***

## 后台多进程

    # Ctrl+C清理处理
    trap "exec ${JOB_BG_CTRL_FIFO_FD}>&-; exec ${JOB_BG_CTRL_FIFO_FD}<&-; exit 1" 2

    # 创建后台进程返回结果用通信管道文件，绑定文件句柄
    mkfifo ${JOB_BG_CTRL_FIFO_NAME}
    eval "exec ${JOB_BG_CTRL_FIFO_FD}<>${JOB_BG_CTRL_FIFO_NAME}"
    rm -f ${JOB_BG_CTRL_FIFO_NAME}

    # 根据后台进程数，初始化通信管道内容
    for ((i=0;i<${BG_JOB_CNT};j++})) {
      echo "" > &${JOB_BG_CTRL_FIFO_FD}
    }

    # 循环直到所有后台进程结束
    while true; do
      # 等待直到某个后台进程结束
      read -u ${JOB_BG_CTRL_FIFO_FD} bg_job_result
      # 后台进程成功
      if [ ${bg_job_result} == "0" ]; then
        # 如果所有后台进程结束，终止循环
        if [ ${all_bg_job_done} == "1" ]; then
          break;
        fi
      # 后台进程失败
      else
        # 如果需要重试，则在通信管道里增加一条初始记录
        if [ ${need_retry} == "1" ]; then
          echo "" > &${JOB_BG_CTRL_FIFO_FD}
        fi
      fi
      {
        # 后台进程处理
        # 输出后台进程结果到通信管道
        echo _job_result_ > &${JOB_BG_CTRL_FIFO_FD}
      } &
    done
    wait

改编自 https://blog.csdn.net/u013694670/article/details/67694195
