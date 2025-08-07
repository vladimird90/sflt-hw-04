# Домашнее задание к занятию «Отказоустойчивость в облаке» - Дьяков Владимир

## Задание 1 

Возьмите за основу [решение к заданию 1 из занятия «Подъём инфраструктуры в Яндекс Облаке»](https://github.com/netology-code/sdvps-homeworks/blob/main/7-03.md#задание-1).

1. Теперь вместо одной виртуальной машины сделайте terraform playbook, который:

- создаст 2 идентичные виртуальные машины. Используйте аргумент [count](https://www.terraform.io/docs/language/meta-arguments/count.html) для создания таких ресурсов;
- создаст [таргет-группу](https://registry.terraform.io/providers/yandex-cloud/yandex/latest/docs/resources/lb_target_group). Поместите в неё созданные на шаге 1 виртуальные машины;
- создаст [сетевой балансировщик нагрузки](https://registry.terraform.io/providers/yandex-cloud/yandex/latest/docs/resources/lb_network_load_balancer), который слушает на порту 80, отправляет трафик на порт 80 виртуальных машин и http healthcheck на порт 80 виртуальных машин.

Рекомендуем изучить [документацию сетевого балансировщика нагрузки](https://cloud.yandex.ru/docs/network-load-balancer/quickstart) для того, чтобы было понятно, что вы сделали.

2. Установите на созданные виртуальные машины пакет Nginx любым удобным способом и запустите Nginx веб-сервер на порту 80.

3. Перейдите в веб-консоль Yandex Cloud и убедитесь, что: 

- созданный балансировщик находится в статусе Active,
- обе виртуальные машины в целевой группе находятся в состоянии healthy.

4. Сделайте запрос на 80 порт на внешний IP-адрес балансировщика и убедитесь, что вы получаете ответ в виде дефолтной страницы Nginx.

*В качестве результата пришлите:*

*1. Terraform Playbook.*

*2. Скриншот статуса балансировщика и целевой группы.*

*3. Скриншот страницы, которая открылась при запросе IP-адреса балансировщика.*

**Решение**

main.tf:
```
terraform {
    required_providers {
        yandex = {
            source = "yandex-cloud/yandex"
        }
    }
    required_version = ">= 0.13"
}

provider "yandex" {
    cloud_id = var.cloud_id
    folder_id = var.folder_id
    service_account_key_file = file("~/key.json")
    zone = "ru-central1-a"
}

resource "yandex_compute_instance" "vm" {
    count = 2
    name = "nginx${count.index}"
    hostname = "nginx${count.index}"
    platform_id = "standard-v3"

    resources {
        cores = 2
        memory = 1
        core_fraction = 20
    }

    scheduling_policy {
        preemptible = true
    }

    boot_disk {
        initialize_params {
            image_id = "fd8e4gcflhhc7odvbuss"
            size = 10
            type = "network-hdd"
        }
    }

    metadata = {
        user-data = file("./cloud-init.yml")
    }

    network_interface {
        subnet_id = var.subnet_id
        nat = true
    }
}

resource "yandex_lb_target_group" "nginx-group" {
    name = "nginx-group"

    target {
        subnet_id = var.subnet_id
        address = "${yandex_compute_instance.vm[0].network_interface.0.ip_address}"
    }

    target {
        subnet_id = var.subnet_id
        address = "${yandex_compute_instance.vm[1].network_interface.0.ip_address}"
    }
}

resource "yandex_lb_network_load_balancer" "nginx-lb" {
    name = "nginx-lb"

    listener {
        name = "web"
        port = 80
        external_address_spec {
            ip_version = "ipv4"
        }
    }

    attached_target_group {
        target_group_id = "${yandex_lb_target_group.nginx-group.id}"

        healthcheck {
            name = "http"

            http_options {
                port = 80
                path = "/"
            }
        }
    }
}

resource "local_file" "inventory" {
    content  = <<-XYZ
    [webservers]
    ${yandex_compute_instance.vm[0].network_interface.0.nat_ip_address}
    ${yandex_compute_instance.vm[1].network_interface.0.nat_ip_address}
    XYZ
    filename = "./hosts.ini"
}
```

![img](img/1-01.png)
![img](img/1-02.png)

---

## Задание 2*

1. Теперь вместо создания виртуальных машин создайте [группу виртуальных машин с балансировщиком нагрузки](https://cloud.yandex.ru/docs/compute/operations/instance-groups/create-with-balancer).

2. Nginx нужно будет поставить тоже автоматизированно. Для этого вам нужно будет подложить файл установки Nginx в user-data-ключ [метадаты](https://cloud.yandex.ru/docs/compute/concepts/vm-metadata) виртуальной машины.

- [Пример файла установки Nginx](https://github.com/nar3k/yc-public-tasks/blob/master/terraform/metadata.yaml).
- [Как подставлять файл в метадату виртуальной машины.](https://github.com/nar3k/yc-public-tasks/blob/a6c50a5e1d82f27e6d7f3897972adb872299f14a/terraform/main.tf#L38)

3. Перейдите в веб-консоль Yandex Cloud и убедитесь, что: 

- созданный балансировщик находится в статусе Active,
- обе виртуальные машины в целевой группе находятся в состоянии healthy.

4. Сделайте запрос на 80 порт на внешний IP-адрес балансировщика и убедитесь, что вы получаете ответ в виде дефолтной страницы Nginx.

*В качестве результата пришлите*

*1. Terraform Playbook.*

*2. Скриншот статуса балансировщика и целевой группы.*

*3. Скриншот страницы, которая открылась при запросе IP-адреса балансировщика.*

**Решение**

main2.tf:
```
terraform {
    required_providers {
        yandex = {
            source = "yandex-cloud/yandex"
        }
    }
    required_version = ">= 0.13"
}

provider "yandex" {
    cloud_id = var.cloud_id
    folder_id = var.folder_id
    service_account_key_file = file("~/.key.json")
    zone = "ru-central1-a"
}

resource "yandex_compute_instance_group" "ig-1" {
    name = "fixed-ig-with-balancer"
    folder_id = var.folder_id
    service_account_id = var.sa_id

    instance_template {
        platform_id = "standard-v3"

        resources {
            cores = 2
            memory = 1
            core_fraction = 20
        }

        scheduling_policy {
            preemptible = true
        }

        boot_disk {
            initialize_params {
                image_id = "fd8e4gcflhhc7odvbuss"
                size = 10
                type = "network-hdd"
            }
        }

        network_interface {
            network_id = "enp3r9hvdqhnteuo7o5n"
            subnet_ids = [var.subnet_id]
            nat = true
        }

        metadata = {
            user-data = file("./cloud-init-2.yml")
        }
    }

    scale_policy {
        fixed_scale {
            size = 2
        }
    }

    allocation_policy {
        zones = ["ru-central1-a"]
    }

    deploy_policy {
        max_unavailable = 1
        max_expansion = 0
    }

    load_balancer {
        target_group_name = "target-group"
    }
}

resource "yandex_lb_network_load_balancer" "nginx-lb" {
    name = "nginx-lb"

    listener {
        name = "web"
        port = 80
        external_address_spec {
            ip_version = "ipv4"
        }
    }

    attached_target_group {
        target_group_id = yandex_compute_instance_group.ig-1.load_balancer.0.target_group_id

        healthcheck {
            name = "http"

            http_options {
                port = 80
                path = "/"
            }
        }
    }
}
```

![img](img/2-01.png)
![img](img/2-02.png)