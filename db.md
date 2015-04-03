# parkinglot数据库设计

标签（空格分隔）： parkinglot wiki db

---

## 用户表（user）
| Column Name   | Datatype  |   PK  |   NN  |   AI  |   Default |   comments    |
| :-------:     | :-----:   | :---: | :---: | :---: |  :-----:  |   :-------:   |
| id            | int       |   T    |  T   |   T   |           |               |
| username      |   varchar(20)     |      |    T   |      |           |               |
| password      |    varchar(20)     |       |   T    |      |           |               |
| email         |    varchar(50)     |       |   T    |      |           |               |
| over          |    double     |       |   T    |      |   0.0        |               |

## 停车场表（parkinglot）
| Column Name   | Datatype  |   PK  |   NN  |   AI  |   Default |   comments    |
| :-------:     | :-----:   | :---: | :---: | :---: |  :-----:  |   :-------:   |
| id            | int       |   T    |  T   |   T   |           |               |
| name          |   varchar(20)     |      |    T   |      |           |               |
| city          |    varchar(20)     |       |   T    |      |           |               |
| address       |    varchar(80)     |       |   T    |      |           |               |
| charge        |    double     |       |   T    |      |   0.0        |               |

## 停车场车位表（lot）
| Column Name   | Datatype      |   PK  |   NN  |   AI  |   Default |   comments    |
| :-------:     | :-----:       | :---: | :---: | :---: |  :-----:  |   :-------:   |
| id            | int           |   T    |  T   |   T   |           |               |
| status        | int           |        |  T   |       |           | 0=空闲，1=占用|
| num           | varchar(10)   |        |  T   |       |           |               |
| parkinglot_id | int           |        |  T   |       |           | foreign key refer parkinglot.id|


## 订单表（order）
| Column Name   | Datatype  |   PK  |   NN  |   AI  |   Default |   comments    |
| :-------:     | :-----:   | :---: | :---: | :---: |  :-----:  |   :-------:   |
| id            | int       |   T    |  T   |   T   |           |               |
| status        | int       |       |  T   |      |           | 0=预定 1=停车中 2=订单结束 |
| start_time    | datetime  |      |       |      |   null    |               |
| end_time      | datetime  |       |       |      |    null    |               |
| order_time    | datetime  |       |       |      | null    |               |
| lot_id        | int       |       |   T    |      |            | foreign key refer lot.id|
| parkinglot_id | int       |       |   T    |      |            | foreign key refer parkinglot.id|
| user_id       | int    |       |   T    |      |            | foreign key refer user.id|

## 管理员表（manager）
| Column Name   | Datatype      |   PK  |   NN  |   AI  |   Default |   comments    |
| :-------:     | :-----:       | :---: | :---: | :---: |  :-----:  |   :-------:   |
| id            | int           |   T    |  T   |       |           |               |
| name          | varchar(20)   |        |  T   |       |           |               |
| password      | varchar(20)   |        |  T   |       |           |               |
| parkinglot_id | int           |        |  T   |       |           | foreign key refer parkinglot.id|



