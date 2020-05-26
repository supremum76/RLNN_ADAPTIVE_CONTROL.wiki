# Переменные модуля
* synapse_learning_rate
* lqv_learning_rate
* d_neuron_learning_rate
* lqv_kernels_usage_threshold_frequency
* lqv_kernels_usage_frequency_learning_rate
* d_neuron_reinit_prob
# Классы
## Synapse
Реализация синапса
### __init__(signal_source, signal_index, weight)
Конструктор синапса.

Параметры:
* signal_source - объект источника сигнала. Источник сигнала должен реализовывать интерфейс Template.SignalSource.
* signal_index - индекс сигнального канала. Источник сигнала может иметь более одного канала. Поэтому для однозначности помимо самого источника сигнала необходимо указать и номер сигнального канала.
* weight - начальный вес синапса. В процессе функционирования вес синапса адаптивно изменяется.
### run()
### signal
### weight
## Dendrite
## LQVNeuron
## DNeuron