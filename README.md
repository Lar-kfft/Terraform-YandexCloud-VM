# Terraform Yandex Cloud VM Deployment

Автоматическое развертывание виртуальной машины в Yandex Cloud с помощью Terraform.

## main.tf
```hcl
terraform {
  required_providers {
    yandex = {
      source = "yandex-cloud/yandex"
    }
  }
}

provider "yandex" {
  token     = var.yc_token
  cloud_id  = var.yc_cloud_id
  folder_id = var.yc_folder_id
  zone      = "ru-central1-a"
}

resource "yandex_compute_instance" "vm" {
  name        = "terraform-vm"
  platform_id = "standard-v3"

  resources {
    cores  = 2
    memory = 2
  }

  boot_disk {
    initialize_params {
      image_id = "fd8vmcue7aajpmeo39kk" # Ubuntu 20.04
      size     = 10
    }
  }

  network_interface {
    subnet_id = yandex_vpc_subnet.subnet.id
    nat       = true
  }

  metadata = {
    ssh-keys = "ubuntu:${file("~/.ssh/id_rsa.pub")}"
  }
}

resource "yandex_vpc_network" "network" {
  name = "terraform-network"
}

resource "yandex_vpc_subnet" "subnet" {
  name           = "terraform-subnet"
  zone           = "ru-central1-a"
  network_id     = yandex_vpc_network.network.id
  v4_cidr_blocks = ["192.168.10.0/24"]
}

output "external_ip" {
  value = yandex_compute_instance.vm.network_interface.0.nat_ip_address
}

output "internal_ip" {
  value = yandex_compute_instance.vm.network_interface.0.ip_address
}
```

## variables.tf
```hcl
variable "yc_token" {
  description = "Yandex Cloud OAuth token"
  type        = string
  sensitive   = true
}

variable "yc_cloud_id" {
  description = "Yandex Cloud ID"
  type        = string
  sensitive   = true
}

variable "yc_folder_id" {
  description = "Yandex Cloud Folder ID"
  type        = string
  sensitive   = true
}
```

## outputs.tf
```hcl
output "vm_info" {
  description = "Information about the created VM"
  value = {
    name        = yandex_compute_instance.vm.name
    external_ip = yandex_compute_instance.vm.network_interface.0.nat_ip_address
    internal_ip = yandex_compute_instance.vm.network_interface.0.ip_address
    fqdn        = yandex_compute_instance.vm.fqdn
  }
}
```

## terraform.tfvars.example
```hcl 
yc_token     = "your_oauth_token"
yc_cloud_id  = "your_cloud_id"
yc_folder_id = "your_folder_id"
```

## Использование
```bash
# Инициализация Terraform
terraform init

# Просмотр плана развертывания
terraform plan

# Развертывание инфраструктуры
terraform apply

# Удаление инфраструктуры
terraform destroy
```

