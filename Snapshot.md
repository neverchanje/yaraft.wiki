# InstallSnapshot

etcd/raft 与原 raft 的 InstallSnapshot 有许多不同。

## Arguments

* lastIndex

* lastTerm

* nodes[] (lastConfig)

## Result

* rejected

* committedIndex

## Receiver Implementation

0. snapshot 的 term 必须不小于当前 term，否则直接忽略。不忽略的 snapshot 需要接收节点转为 follower。

1. 如果 snap.lastIndex <= committedIndex，则说明没有必要进行 snapshot
   - 不写 snapshot

2. 如果现有日志集中含有日志项 {index: lastIndex, term: lastTerm} （此时保证 lastIndex > committedIndex）
   - 不写 snapshot 并更新 committedIndex = lastIndex

3. 不论是否写 snapshot 都发送 MsgAppResp，告知 leader 当前的 committedIndex。

4. 如果 snapshot 有意义，则写 snapshot，并更新 configuration，更新集群节点的 snapshot。