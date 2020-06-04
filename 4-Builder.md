# Методы

## randomized_lqv_subnet_builder() -> LQVSubnet

Рандомизированный конструктор LQV-подсети.

Параметры:
* sensors (required)
* number_of_neurons (required)
* min_number_of_synapses (required)
* max_number_of_synapses (required)
* min_number_of_dendrites (required)
* max_number_of_dendrites (required)
* min_number_of_kernels (required)
* max_number_of_kernels (required)

## randomized_d_subnet_builder() -> DSubnet

Рандомизированный конструктор D-подсети.

Параметры:
* lqv_subnet (required)
* number_of_layers (required)
* number_of_neurons (required)
* min_number_of_synapses (required)
* max_number_of_synapses (required)
* min_number_of_dendrites (required)
* max_number_of_dendrites (required)
* min_number_of_kernels (required)
* max_number_of_kernels (required)
* recurrent_computing (required)