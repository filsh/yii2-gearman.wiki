When we run command:
```bash
./yii gearman/start
```
to enable multiple workers, it will take up 1.0% CPU for each worker.

but when we run a gearman worker that use the gearman official all sample code. it seems not take up any CPU.

So when we use this plugin, in idle periods, CPU resource consumption is too large, we will get a high load for server.

How to solve it?

Advance Thanks.