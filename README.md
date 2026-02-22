# ML9

Установил всю систему и настроил GPU time-slicing по гайду: <br>

`https://habr.com/ru/articles/974144/`

<br>

3.Реализовать GPU scheduling для training jobs: <br>

Ну суобственно так как было слеоан time-slicing, то всё работает, надо было только проверить (проверил на 3-х jobs) <br>

<img width="491" height="66" alt="image" src="https://github.com/user-attachments/assets/54753694-8471-42a6-a4b6-ba8231d8cb28" /> <br>

<br>

4.Настроить autoscaling на основе GPU utilization: <br>

Устанвоил Keda
```
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: gpu-workload-scaledobject
spec:
  scaleTargetRef:
    name: gpu-workload
  minReplicaCount: 1
  maxReplicaCount: 5
  triggers:
  - type: prometheus
    metadata:
      serverAddress: http://10.101.54.216:9090
      metricName: gpu_utilization_keda
      query: avg(DCGM_FI_DEV_GPU_UTIL{namespace="monitoring",pod="dcgm-exporter-6l9fd"})
      threshold: "50"
```

итог: <br>

<img width="1142" height="68" alt="image" src="https://github.com/user-attachments/assets/0d76f92d-d7f1-4395-ab3b-134a171244d8" /> <br>

<br>


5. Оптимизировать batch sizes и memory usage<br>

<br>

```
apiVersion: batch/v1
kind: Job
metadata:
  name: batch-optimizer
spec:
  template:
    spec:
      containers:
      - name: optimizer
        image: tensorflow/tensorflow:2.13.0-gpu
        command: ["python3", "-c"]
        args:
          - |
            import tensorflow as tf
            print(' Тестируем batch sizes на GTX 1650 (4GB)')
            print('='*50)

            model = tf.keras.Sequential([tf.keras.layers.Dense(1024, input_shape=(224,224,3))])

            for batch in [1, 2, 4, 8, 16, 24, 32, 48]:
                try:
                    x = tf.random.normal((batch, 224, 224, 3))
                    mem_before = tf.config.experimental.get_memory_info('GPU:0')['current'] / 1024**2
                    model(x)
                    mem_after = tf.config.experimental.get_memory_info('GPU:0')['current'] / 1024**2
                    print(f'Batch {batch:2d}: {mem_after-mem_before:5.1f}MB ')
                    tf.keras.backend.clear_session()
                    optimal = batch
                except:
                    print(f'Batch {batch:2d}: OOM ')
                    break

            print('='*50)
            print(f' Оптимальный batch size: {optimal}')
            print(f' Для запаса используй: {int(optimal*0.8)}')
            print('='*50)
        resources:
          limits:
            nvidia.com/gpu: 1
      restartPolicy: Never
```
<br>

ИТОГ: <br>
```
 Тестируем batch sizes на GTX 1650 (4GB)
==================================================
Batch  1:   0.0MB 
Batch  2:   0.0MB 
Batch  4:   0.0MB 
Batch  8: OOM 
==================================================
 Оптимальный batch size: 4
 Для запаса используй: 3
==================================================
```


Ну и мониторинг: <br>

<img width="1764" height="191" alt="image" src="https://github.com/user-attachments/assets/903b9586-9299-4450-8dba-ce22b04abd5d" /> <br>

<br>

<img width="1853" height="431" alt="image" src="https://github.com/user-attachments/assets/7f956197-634c-4782-acfe-0e2f93215d06" /> <br>

<br>

<img width="1518" height="743" alt="image" src="https://github.com/user-attachments/assets/9dd30ccd-68f7-44f9-8b6e-d7ab47be14d7" />

















