参考：https://github.com/redis/jedis/issues/3093
临时处理手段

1、读取排队消息
XPENDING mystream mygroup - + 1000
XACK mystream mygroup id1 id2 id3 ...

2、执行脚本
while (true) {
    List<PendingEntry> list = xpeding(..., count=100);

    if (list.isEmpty()) break;

    List<String> ids = list.stream()
        .map(PendingEntry::getId)
        .collect(Collectors.toList());

    jedis.xack("mystream", "mygroup", ids.toArray(new String[0]));
}
3、重建消费者组
XGROUP DESTROY mystream mygroup
XGROUP CREATE mystream mygroup $ MKSTREAM
