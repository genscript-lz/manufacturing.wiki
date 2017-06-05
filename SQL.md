/*
SQLyog Ultimate v9.10 
MySQL - 5.6.26-log : Database - manufacturing
*********************************************************************
*/


/*!40101 SET NAMES utf8 */;

/*!40101 SET SQL_MODE=''*/;

/*!40014 SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0 */;
/*!40014 SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0 */;
/*!40101 SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='NO_AUTO_VALUE_ON_ZERO' */;
/*!40111 SET @OLD_SQL_NOTES=@@SQL_NOTES, SQL_NOTES=0 */;
CREATE DATABASE /*!32312 IF NOT EXISTS*/`manufacturing` /*!40100 DEFAULT CHARACTER SET utf8 */;

USE `manufacturing`;

/*Table structure for table `antibody_opr_experiment_datas` */

DROP TABLE IF EXISTS `antibody_opr_experiment_datas`;

CREATE TABLE `antibody_opr_experiment_datas` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `wo_operation_id` int(11) DEFAULT NULL COMMENT 'foreign key reference manufacturing.wo_operations(id)',
  `experiment_data_type` varchar(255) DEFAULT NULL COMMENT 'antibody_bleed/antibody_elisa',
  `host_name` varchar(100) DEFAULT NULL COMMENT 'rabit/Mouse and so on',
  `host_amount` int(11) DEFAULT NULL,
  `host_no` varchar(255) DEFAULT NULL COMMENT 'host number',
  `experimental_result` varchar(100) DEFAULT NULL,
  `volume` varchar(20) DEFAULT NULL,
  `location` varchar(255) DEFAULT NULL,
  `remains` varchar(255) DEFAULT NULL,
  `remains_location` varchar(255) DEFAULT NULL,
  `COMMENT` text,
  `disable_flag` tinyint(4) DEFAULT '0' COMMENT '标志实验数据是否有用，1标志有用，0标志无用',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=145413 DEFAULT CHARSET=utf8 COMMENT='For antibody operation experiment datas ,the antibody operation is for specific work order operation';

/*Table structure for table `antibody_opr_purification_results` */

DROP TABLE IF EXISTS `antibody_opr_purification_results`;

CREATE TABLE `antibody_opr_purification_results` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `ref_id` int(11) NOT NULL COMMENT 'foreign key reference manufacturing.wo_operations(id)',
  `experiment_date` datetime DEFAULT NULL,
  `host_no` varchar(255) DEFAULT NULL,
  `titer` varchar(50) DEFAULT NULL,
  `loading` varchar(255) DEFAULT NULL,
  `remains_gel` varchar(100) DEFAULT NULL,
  `concentration` varchar(500) DEFAULT NULL,
  `volume` decimal(11,3) DEFAULT NULL,
  `quantity` decimal(11,3) DEFAULT NULL,
  `purity` varchar(30) DEFAULT NULL,
  `comment` text,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='For antibody operation purification results ,the antibody operation is for specific work order operation';

/*Table structure for table `antibody_wo_experiment_datas` */

DROP TABLE IF EXISTS `antibody_wo_experiment_datas`;

CREATE TABLE `antibody_wo_experiment_datas` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `wo_order_no` int(11) NOT NULL COMMENT 'reference work_orders.order_no',
  `host_no` varchar(255) DEFAULT NULL COMMENT 'host number',
  `datas` varchar(500) DEFAULT NULL COMMENT '通常由生产部门上传，数据以逗号隔开',
  `form` varchar(50) DEFAULT NULL COMMENT 'Liquid or Solid',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='记录抗体工单在生产过程中的实验数据以便形成曲线图 ';

/*Table structure for table `commission_cost_center` */

DROP TABLE IF EXISTS `commission_cost_center`;

CREATE TABLE `commission_cost_center` (
  `id` int(10) NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `code` char(6) NOT NULL COMMENT 'SAP编码',
  `name` varchar(100) DEFAULT NULL COMMENT '名称',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(10) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modifid_by` int(11) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=30 DEFAULT CHARSET=utf8 COMMENT='SAP成本中心对应表';

/*Table structure for table `documents` */

DROP TABLE IF EXISTS `documents`;

CREATE TABLE `documents` (
  `doc_id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `ref_type` varchar(30) DEFAULT NULL COMMENT 'MANU_WORKORDER/MANU_WOOPERATION',
  `ref_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.work_orders(order_no)',
  `doc_name` varchar(250) DEFAULT NULL,
  `doc_type` varchar(30) DEFAULT NULL,
  `file_type` varchar(30) DEFAULT NULL,
  `file_path` varchar(250) DEFAULT NULL,
  `description` varchar(250) DEFAULT NULL,
  `old_flag` tinyint(4) DEFAULT '0' COMMENT '标志是否是老文件，1标识为老文件，0标志为新',
  `overdue_flag` varchar(1) DEFAULT NULL COMMENT '是否为过期文件的标识',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  `check_code` varchar(32) DEFAULT NULL COMMENT 'md5码',
  `doc_size` bigint(18) DEFAULT NULL COMMENT '文件大小(字节)',
  `from_type` tinyint(4) DEFAULT '0' COMMENT '来源类型',
  `last_download_timestamp` datetime DEFAULT NULL COMMENT '最后一次下载时间',
  `last_download_by` int(11) DEFAULT NULL COMMENT '下载人',
  `download_count` int(10) DEFAULT '0' COMMENT '下载次数',
  PRIMARY KEY (`doc_id`),
  KEY `ref_id` (`ref_id`,`ref_type`),
  KEY `file_path` (`file_path`)
) ENGINE=InnoDB AUTO_INCREMENT=961371 DEFAULT CHARSET=utf8 COMMENT='The documents for work orders and work operarions';

/*Table structure for table `ds_plate_items` */

DROP TABLE IF EXISTS `ds_plate_items`;

CREATE TABLE `ds_plate_items` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `plate_no` varchar(20) NOT NULL COMMENT 'reference manufacturing.ds_plates',
  `work_order_no` int(11) NOT NULL COMMENT 'reference manufacturing.work_orders',
  `sample_barcode` varchar(20) DEFAULT NULL,
  `plate_position` varchar(5) DEFAULT NULL,
  `qv_comment` varchar(255) DEFAULT NULL,
  `received_date` datetime DEFAULT NULL,
  `concerntration_value` varchar(100) DEFAULT NULL,
  `plate_end` tinyint(4) DEFAULT NULL,
  `file_analysis_flag` tinyint(4) DEFAULT '0' COMMENT '文件分析标志位，1标识分析过',
  `status` varchar(30) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `work_order_no` (`work_order_no`),
  KEY `plate_no` (`plate_no`)
) ENGINE=InnoDB AUTO_INCREMENT=80921 DEFAULT CHARSET=utf8 COMMENT='More than one work order can put on one plate';

/*Table structure for table `ds_plates` */

DROP TABLE IF EXISTS `ds_plates`;

CREATE TABLE `ds_plates` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `plate_no` varchar(20) NOT NULL,
  `name` varchar(255) DEFAULT NULL,
  `nums` int(11) DEFAULT '0',
  `layout` tinyint(4) DEFAULT '1',
  `control_value` int(11) DEFAULT NULL,
  `status` varchar(30) DEFAULT NULL,
  `warehouse_id` int(11) DEFAULT NULL,
  `storage_id` int(11) DEFAULT NULL,
  `location_code` varchar(20) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `plate_no` (`plate_no`)
) ENGINE=InnoDB AUTO_INCREMENT=2033 DEFAULT CHARSET=utf8 COMMENT='The plates are for DNA sequence';

/*Table structure for table `email_mapping` */

DROP TABLE IF EXISTS `email_mapping`;

CREATE TABLE `email_mapping` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `event` varchar(30) CHARACTER SET utf8 COLLATE utf8_bin NOT NULL COMMENT 'email匹配的事件，比如报工失败事件',
  `to_email` varchar(200) CHARACTER SET utf8 COLLATE utf8_bin NOT NULL COMMENT '邮箱地址',
  `cc_email` varchar(100) CHARACTER SET utf8 COLLATE utf8_bin DEFAULT NULL COMMENT 'cc email地址',
  `work_center` int(11) DEFAULT NULL COMMENT 'refer to work_centers.work_center_id',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=10 DEFAULT CHARSET=utf8 COMMENT='存储email与某种事件的匹配关系，比如报工失败事件对应发送的email';

/*Table structure for table `gene_department` */

DROP TABLE IF EXISTS `gene_department`;

CREATE TABLE `gene_department` (
  `department_id` int(18) NOT NULL AUTO_INCREMENT,
  `department_name` varchar(100) NOT NULL,
  `work_group_id` int(18) DEFAULT NULL,
  `work_center_id` int(18) DEFAULT NULL,
  `status` varchar(20) NOT NULL DEFAULT 'ACTIVE',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(18) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(18) NOT NULL,
  PRIMARY KEY (`department_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `gene_doc` */

DROP TABLE IF EXISTS `gene_doc`;

CREATE TABLE `gene_doc` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `order_number` varchar(64) DEFAULT NULL,
  `doc_name` varchar(500) DEFAULT NULL,
  `doc_path` varchar(500) DEFAULT NULL,
  `remark` varchar(1000) DEFAULT NULL COMMENT '备注',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8 COMMENT='gene订单的文档清单';

/*Table structure for table `gene_item` */

DROP TABLE IF EXISTS `gene_item`;

CREATE TABLE `gene_item` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `wo_order_no` int(11) DEFAULT NULL COMMENT 'itemId',
  `process_instance_id` varchar(64) DEFAULT NULL COMMENT '流程实例id',
  `order_item_id` int(11) DEFAULT NULL,
  `order_number` varchar(64) DEFAULT NULL,
  `status` varchar(64) DEFAULT NULL COMMENT '状态',
  `item_no` varchar(64) DEFAULT NULL,
  `sub_item_no` varchar(32) DEFAULT NULL COMMENT '拆分子片段',
  `mix_no` varchar(32) DEFAULT NULL COMMENT 'mix号，最小生产单位',
  `size` varchar(64) DEFAULT NULL COMMENT '大小',
  `gc_content` varchar(64) DEFAULT NULL COMMENT 'GC含量',
  `joint_manner` varchar(64) DEFAULT NULL COMMENT '拼接方式',
  `ggatcc1` varchar(64) DEFAULT NULL COMMENT '酶切位点1',
  `competence` varchar(32) DEFAULT NULL COMMENT '感受态',
  `resistance` varchar(64) DEFAULT NULL COMMENT '抗性',
  `bacteria_oligo` varchar(64) DEFAULT NULL COMMENT 'bacteria_oligo',
  `bacteria_results` varchar(64) DEFAULT NULL COMMENT '菌检结果',
  `sequencing_oligo` varchar(1000) DEFAULT NULL COMMENT '测序序引物',
  `sequence` mediumtext COMMENT '序列',
  `new_oligo_remark` varchar(1000) DEFAULT NULL COMMENT '新引物备注',
  `new_oligo_status` varchar(64) DEFAULT NULL COMMENT '新引物状态',
  `mutation_status` varchar(64) DEFAULT NULL COMMENT '突变状态',
  `mutation_remark` varchar(1000) DEFAULT NULL COMMENT '突变备注',
  `correct_clone` varchar(64) DEFAULT NULL COMMENT '正确克隆',
  `clone_type` varchar(64) DEFAULT NULL COMMENT '克隆方式',
  `clone_site1` varchar(64) DEFAULT NULL COMMENT '克隆位点1',
  `clone_site2` varchar(64) DEFAULT NULL COMMENT '克隆位点2',
  `operation_status` varchar(64) DEFAULT NULL COMMENT '连转状态',
  `operation_remark` varchar(1000) DEFAULT NULL COMMENT '连转备注',
  `clone_vector` varchar(100) DEFAULT NULL COMMENT 'clone vector',
  `oligo1` varchar(64) DEFAULT NULL COMMENT '引物1',
  `oligo2` varchar(64) DEFAULT NULL COMMENT '引物2',
  `plasmid` varchar(64) DEFAULT NULL COMMENT '质粒',
  `connection_no` int(11) DEFAULT NULL COMMENT '连转编号，板子选择item时的对应关系',
  `remark` varchar(1000) DEFAULT NULL COMMENT '备注',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  `ggatcc2` varchar(64) DEFAULT NULL COMMENT '酶切位点2',
  `ggatcc_remark` varchar(256) DEFAULT NULL COMMENT '酶切备注',
  `clone` varchar(64) DEFAULT NULL COMMENT '克隆',
  `is_start` int(1) DEFAULT NULL COMMENT '状态标识1-满足直接发起生产 ',
  `is_break` int(1) DEFAULT NULL COMMENT '状态标识1--流程终止',
  `from_id` int(11) DEFAULT NULL COMMENT '关联下引物内单的id',
  `up_date` datetime DEFAULT NULL COMMENT '上传表格时间',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=12040 DEFAULT CHARSET=utf8 COMMENT='gene_item表';

/*Table structure for table `gene_mutation_scheme` */

DROP TABLE IF EXISTS `gene_mutation_scheme`;

CREATE TABLE `gene_mutation_scheme` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `gene_id` int(11) DEFAULT NULL COMMENT 'geneId',
  `gene_name` varchar(64) DEFAULT NULL COMMENT '基因名称',
  `oligo1` varchar(32) DEFAULT NULL,
  `oligo2` varchar(32) DEFAULT NULL COMMENT '引物名称',
  `plasmid` varchar(64) DEFAULT NULL COMMENT '质粒',
  `remark` varchar(256) DEFAULT NULL COMMENT '备注',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  `is_visibile` int(1) DEFAULT NULL COMMENT '是否显示，0-不显示，1-显示',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=8 DEFAULT CHARSET=utf8 COMMENT='gene_mutation_scheme  基因突变方案表';

/*Table structure for table `gene_oligo_scheme` */

DROP TABLE IF EXISTS `gene_oligo_scheme`;

CREATE TABLE `gene_oligo_scheme` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `gene_id` int(11) DEFAULT NULL COMMENT 'geneId',
  `gene_name` varchar(64) DEFAULT NULL COMMENT '基因名称',
  `remark` varchar(256) DEFAULT NULL COMMENT '备注',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  `is_visibile` int(1) DEFAULT NULL COMMENT '是否显示，0-不显示，1-显示',
  `oligo_scheme` varchar(64) DEFAULT NULL COMMENT '新引物方案',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=1820 DEFAULT CHARSET=utf8 COMMENT='gene_oligo_scheme 基因新引物方案';

/*Table structure for table `gene_operation_scheme` */

DROP TABLE IF EXISTS `gene_operation_scheme`;

CREATE TABLE `gene_operation_scheme` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `gene_id` int(11) DEFAULT NULL COMMENT 'geneId',
  `gene_name` varchar(64) DEFAULT NULL COMMENT '基因名称',
  `clone` varchar(32) DEFAULT NULL COMMENT '克隆',
  `ggatcc1` varchar(32) DEFAULT NULL COMMENT ' 酶切位点1 ',
  `ggatcc2` varchar(32) DEFAULT NULL COMMENT ' 酶切位点2',
  `size` varchar(32) DEFAULT NULL COMMENT '大小',
  `remark` varchar(256) DEFAULT NULL COMMENT '备注',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  `is_visibile` int(1) DEFAULT NULL COMMENT '是否显示，0-不显示，1-显示',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=12 DEFAULT CHARSET=utf8 COMMENT='gene_operation_scheme 基因连转片段';

/*Table structure for table `gene_operation_vector` */

DROP TABLE IF EXISTS `gene_operation_vector`;

CREATE TABLE `gene_operation_vector` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `gene_id` int(11) DEFAULT NULL COMMENT 'geneId',
  `gene_name` varchar(64) DEFAULT NULL COMMENT '基因名称',
  `clone_type` varchar(32) DEFAULT NULL COMMENT '克隆方式',
  `competence` varchar(32) DEFAULT NULL COMMENT '感受态',
  `resistance` varchar(32) DEFAULT NULL COMMENT '抗性',
  `clone_vector` varchar(100) DEFAULT NULL COMMENT 'clone vector',
  `clone_site1` varchar(32) DEFAULT NULL COMMENT '克隆位点1',
  `clone_site2` varchar(32) DEFAULT NULL COMMENT '克隆位点2',
  `remark` varchar(256) DEFAULT NULL COMMENT '备注',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  `is_visibile` int(1) DEFAULT NULL COMMENT '是否显示，0-不显示，1-显示',
  `size` varchar(32) DEFAULT NULL COMMENT '大小',
  `buffer` varchar(64) DEFAULT NULL COMMENT 'buffer',
  `sample_volume` varchar(64) DEFAULT NULL COMMENT '加样量',
  `handover` varchar(64) DEFAULT NULL COMMENT '交接',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=111 DEFAULT CHARSET=utf8 COMMENT='gene_operation_vector 基因连转载体';

/*Table structure for table `gene_scheme_number` */

DROP TABLE IF EXISTS `gene_scheme_number`;

CREATE TABLE `gene_scheme_number` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `gene_id` int(11) DEFAULT NULL COMMENT 'geneId',
  `scheme_type` varchar(4) DEFAULT NULL COMMENT '方案类型;1-新引物PCR,2-连接转化,3-酶切方案,4-突变PCR',
  `scheme_number` varchar(16) DEFAULT NULL COMMENT '编号',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  `scheme_id` int(11) DEFAULT NULL COMMENT '方案id',
  `group_name` varchar(32) DEFAULT NULL COMMENT '小组',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=63 DEFAULT CHARSET=utf8 COMMENT='gene_scheme_number  基因方案编号表';

/*Table structure for table `gene_user_group` */

DROP TABLE IF EXISTS `gene_user_group`;

CREATE TABLE `gene_user_group` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) NOT NULL COMMENT 'user id',
  `work_group_id` int(11) NOT NULL COMMENT 'group id',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL COMMENT 'refer to system.users(user_id)',
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL COMMENT 'refer to system.users(user_id)',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=21 DEFAULT CHARSET=utf8 COMMENT='基因组别与对应的公用账户表';

/*Table structure for table `inter_mes_to_sap_wo_assign` */

DROP TABLE IF EXISTS `inter_mes_to_sap_wo_assign`;

CREATE TABLE `inter_mes_to_sap_wo_assign` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `AUFNR` varchar(12) DEFAULT NULL COMMENT 'sap生产订单编码',
  `GAMNG` varchar(20) DEFAULT NULL COMMENT '数量',
  `GMEIN` varchar(3) DEFAULT NULL COMMENT '单位\n            单位',
  `GSTRP` varchar(8) DEFAULT NULL COMMENT 'CC日期',
  `GLTRP` varchar(8) DEFAULT NULL COMMENT '生产结束日期',
  `ARBPL` varchar(50) DEFAULT NULL COMMENT '根据工作中心修改sap工单的routing的workcenter',
  `ZWONO_UPPER` varchar(12) DEFAULT NULL COMMENT '上阶SAP工单号/项目号（CO内部订单号）',
  `ZKOSTL_SUB` varchar(10) DEFAULT NULL COMMENT '委托部门',
  `ZMESSDINO` varchar(20) DEFAULT NULL COMMENT 'Order System-SDI No',
  `TXT04` varchar(4) DEFAULT NULL COMMENT '订单状态',
  `ZMESWONO` varchar(12) DEFAULT NULL COMMENT 'MES工单号码',
  `status` varchar(20) DEFAULT NULL COMMENT '判读是否已经成功将数据发给SAP',
  `message` varchar(1000) DEFAULT NULL COMMENT '失败时SAP返回的消息',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(20) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` varchar(20) NOT NULL,
  `order_number` char(10) DEFAULT NULL,
  `item_no` varchar(6) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `warehouse_id` (`ZMESWONO`),
  KEY `order_number` (`order_number`,`item_no`),
  KEY `AUFNR` (`AUFNR`)
) ENGINE=InnoDB AUTO_INCREMENT=446634 DEFAULT CHARSET=utf8 COMMENT='mes将分单数据传递给sap接口表';

/*Table structure for table `inter_mes_to_sap_wo_claim` */

DROP TABLE IF EXISTS `inter_mes_to_sap_wo_claim`;

CREATE TABLE `inter_mes_to_sap_wo_claim` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `AUFNR` varchar(12) DEFAULT NULL COMMENT 'sap生产订单编码',
  `MENGE` varchar(20) DEFAULT NULL COMMENT '报工数量',
  `ZTPPACT` varchar(20) DEFAULT NULL COMMENT 'tpp act',
  `ZBGRQ` varchar(8) DEFAULT NULL COMMENT '报工日期',
  `ZSHIPABLE` varchar(1) DEFAULT NULL COMMENT 'shippable标识',
  `ZPCBS` varchar(1) DEFAULT NULL COMMENT '批次标识',
  `MESPH` varchar(100) DEFAULT NULL COMMENT '批次号码',
  `ZSHIPTEMP` varchar(10) DEFAULT NULL COMMENT '发货温度',
  `ZSTOCKTEMP` varchar(10) DEFAULT NULL COMMENT '存储温度',
  `ZZZRQ` varchar(8) DEFAULT NULL COMMENT '制造日期',
  `TXT04` varchar(4) DEFAULT NULL COMMENT '订单状态（PCNF或CNF）',
  `ZMESSDINO` varchar(20) DEFAULT NULL COMMENT 'Order System-SDI No',
  `status` varchar(20) DEFAULT NULL COMMENT '判读是否已经成功将数据发给SAP',
  `message` varchar(1000) DEFAULT NULL COMMENT '失败时SAP返回的消息',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(20) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` varchar(20) NOT NULL,
  `order_number` char(10) DEFAULT NULL,
  `item_no` varchar(6) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `order_number` (`order_number`,`item_no`)
) ENGINE=InnoDB AUTO_INCREMENT=193704 DEFAULT CHARSET=utf8 COMMENT='mes将分单数据传递给sap接口表';

/*Table structure for table `inter_sap_wo_to_mes` */

DROP TABLE IF EXISTS `inter_sap_wo_to_mes`;

CREATE TABLE `inter_sap_wo_to_mes` (
  `AUFNR` varchar(12) NOT NULL COMMENT 'sap生产订单编码',
  `AUART` varchar(4) DEFAULT NULL COMMENT '订单类型\n            订单类型\n            订单类型',
  `WERKS` varchar(4) DEFAULT NULL COMMENT '工厂',
  `MATNR` varchar(18) DEFAULT NULL COMMENT '订单抬头物料编码',
  `MATXT` varchar(40) DEFAULT NULL COMMENT '订单描述（无物料）',
  `GAMNG` varchar(20) DEFAULT NULL COMMENT '数量',
  `GMEIN` varchar(3) DEFAULT NULL COMMENT '单位\n            单位',
  `GSTRP` varchar(8) DEFAULT NULL COMMENT 'CC日期',
  `GLTRP` varchar(8) DEFAULT NULL COMMENT '生产结束日期',
  `ZTPPIQR` varchar(13) DEFAULT NULL COMMENT 'TPP-IQR',
  `ARBPL` varchar(50) DEFAULT NULL COMMENT '受托工作中心',
  `ZWONO_UPPER` varchar(12) DEFAULT NULL COMMENT '上阶SAP工单号/项目号（CO内部订单号）',
  `ZKOSTL_SUB` varchar(10) DEFAULT NULL COMMENT '委托部门',
  `ZMESSDINO` varchar(20) DEFAULT NULL COMMENT 'Order System-SDI No',
  `TXT04` varchar(4) DEFAULT NULL COMMENT 'CRTD(创建)、REL(释放)、DLT(删除)\n            遇到DLT状态，你要把你的订单做删除标记不可用\n            遇到CRTD，你要创建或者修改订单信息\n            遇到REL，你要修改订单信息\n            ',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(20) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` varchar(20) NOT NULL,
  `order_number` char(10) DEFAULT NULL,
  `item_no` varchar(6) DEFAULT NULL,
  PRIMARY KEY (`AUFNR`),
  KEY `warehouse_id` (`AUART`),
  KEY `work_center_id` (`MATNR`),
  KEY `order_number` (`order_number`,`item_no`),
  KEY `ZMESSDINO` (`ZMESSDINO`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='sap将wo传递给mes接口表，只插入，不更新删除';

/*Table structure for table `manufacturing_clerks` */

DROP TABLE IF EXISTS `manufacturing_clerks`;

CREATE TABLE `manufacturing_clerks` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `clerk_id` int(11) NOT NULL COMMENT 'reference system.users(user_id)',
  `work_group_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.work_groups(work_group_id)',
  `work_center_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.work_centers(work_center_id)',
  `comment` varchar(250) DEFAULT NULL,
  `status` varchar(20) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  `mapping_id` int(11) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `work_group_id` (`work_group_id`),
  KEY `work_center_id` (`work_center_id`),
  KEY `clerk_id` (`clerk_id`)
) ENGINE=InnoDB AUTO_INCREMENT=10427 DEFAULT CHARSET=utf8 COMMENT='Assign permissions for manufacturing module';

/*Table structure for table `oligo_design` */

DROP TABLE IF EXISTS `oligo_design`;

CREATE TABLE `oligo_design` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `gene_id` int(11) DEFAULT NULL COMMENT 'geneId',
  `order_number` varchar(64) DEFAULT NULL,
  `oligo_name` varchar(64) DEFAULT NULL COMMENT '引物名称',
  `sequence` mediumtext COMMENT '序列',
  `length` int(11) DEFAULT NULL COMMENT '长度',
  `purfication` varchar(32) DEFAULT NULL COMMENT '纯化',
  `position` varchar(50) DEFAULT NULL COMMENT '位置',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=17 DEFAULT CHARSET=utf8 COMMENT='oligo_design引物设计';

/*Table structure for table `oligo_item` */

DROP TABLE IF EXISTS `oligo_item`;

CREATE TABLE `oligo_item` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `process_instance_id` varchar(64) DEFAULT NULL COMMENT '流程实例id',
  `turn_no` varchar(64) DEFAULT NULL COMMENT '轮次号',
  `order_item_id` int(11) NOT NULL COMMENT '和workorder的orderItemId对应',
  `order_no` varchar(10) DEFAULT NULL COMMENT 'order编号',
  `item_no` int(11) DEFAULT NULL COMMENT 'item编号',
  `status` varchar(64) DEFAULT NULL COMMENT '状态',
  `update_status_node_id` varchar(64) DEFAULT NULL COMMENT '更新状态的节点ID',
  `plate_no` varchar(64) DEFAULT NULL COMMENT '板号',
  `column_no` int(11) DEFAULT NULL COMMENT '柱号',
  `shortchar1` varchar(255) DEFAULT NULL COMMENT '测量OD值',
  `shortchar2` varchar(255) DEFAULT NULL COMMENT '每1管OD值',
  `shortchar3` varchar(255) DEFAULT NULL COMMENT '每1管分装量 ul ',
  `remark` varchar(512) DEFAULT NULL COMMENT '合成失败备注',
  `oligo_name` varchar(64) NOT NULL DEFAULT '',
  `bp` varchar(64) DEFAULT NULL COMMENT 'bp',
  `od` varchar(64) DEFAULT NULL COMMENT 'od',
  `vials` varchar(64) DEFAULT NULL COMMENT '管数',
  `mw` varchar(64) DEFAULT NULL COMMENT 'mw',
  `label` varchar(255) DEFAULT NULL COMMENT 'mix信息',
  `resynthes_flag` varchar(1) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `order_item_id` (`order_item_id`),
  KEY `order_no` (`order_no`,`item_no`),
  KEY `process_instance_id` (`process_instance_id`),
  KEY `oligo_name` (`oligo_name`)
) ENGINE=InnoDB AUTO_INCREMENT=603496 DEFAULT CHARSET=utf8;

/*Table structure for table `oligo_main` */

DROP TABLE IF EXISTS `oligo_main`;

CREATE TABLE `oligo_main` (
  `turn_no` varchar(64) NOT NULL COMMENT '轮次号',
  `process_instance_id` varchar(64) DEFAULT NULL COMMENT '流程实例id',
  `source` varchar(30) DEFAULT NULL COMMENT '工单类型',
  `machine_no` varbinary(64) DEFAULT NULL COMMENT '机器号',
  `min_schdl_prod_cmplt_date` varchar(32) DEFAULT NULL COMMENT '最小完成时间',
  `group_id` int(11) DEFAULT NULL COMMENT '所在组',
  `remark` text COMMENT '备注',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`turn_no`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='oligo轮次信息表';

/*Table structure for table `oligo_ms_item` */

DROP TABLE IF EXISTS `oligo_ms_item`;

CREATE TABLE `oligo_ms_item` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT COMMENT 'pk id',
  `plate_no` varchar(10) NOT NULL COMMENT '板号',
  `column_no` varchar(10) DEFAULT NULL COMMENT '被安放的items所在孔位置',
  `index_no` tinyint(4) DEFAULT NULL COMMENT '当前处于板子的位置',
  `oligo_item_id` int(11) NOT NULL COMMENT '关联oligo_items表主键',
  `status` varchar(10) DEFAULT NULL COMMENT '状态',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'date record created',
  `created_by` int(11) NOT NULL COMMENT 'refer to system.users(user_id)',
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'date record modified',
  `modified_by` int(11) NOT NULL COMMENT 'refer to system.users(user_id)',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=901 DEFAULT CHARSET=utf8 COMMENT='保存Oligo MS 板上的孔信息';

/*Table structure for table `oligo_ms_plate` */

DROP TABLE IF EXISTS `oligo_ms_plate`;

CREATE TABLE `oligo_ms_plate` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT COMMENT '自增id',
  `plate_no` varchar(10) NOT NULL COMMENT '板号',
  `used_num` bigint(4) DEFAULT NULL COMMENT '已经使用的孔数',
  `used_date` datetime DEFAULT NULL COMMENT '被使用的时间 ',
  `group_id` int(11) DEFAULT NULL COMMENT '组别ID',
  `group_name` varchar(64) DEFAULT NULL COMMENT '组别名称',
  `path` varchar(500) DEFAULT NULL COMMENT '保存下载MS Plate Excel文件输入的path',
  `index_no` smallint(2) DEFAULT NULL COMMENT '1\\2\\3\\4\\5\\6 抽屉位置号',
  `status` varchar(10) DEFAULT NULL COMMENT '状态',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'date record created',
  `created_by` int(11) NOT NULL COMMENT 'refer to system.users(user_id)',
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'date record modified',
  `modified_by` int(11) NOT NULL COMMENT 'refer to system.users(user_id)',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=397 DEFAULT CHARSET=utf8 COMMENT='存放引物MS 板信息的表';

/*Table structure for table `oligo_pcr_item` */

DROP TABLE IF EXISTS `oligo_pcr_item`;

CREATE TABLE `oligo_pcr_item` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `pcr_turn_no` varchar(64) DEFAULT NULL COMMENT 'pcr_no轮次号',
  `oligo_turn_no` varchar(64) DEFAULT NULL COMMENT '轮次号',
  `gene_group_name` varchar(64) NOT NULL COMMENT 'gene group name',
  `oligo_order_number` varchar(64) DEFAULT NULL COMMENT 'oligo order编号',
  `gene_order_number` varchar(64) DEFAULT NULL COMMENT 'gene order编号',
  `mix_no` varchar(32) DEFAULT NULL COMMENT 'mix号，最小生产单位',
  `qc_date` datetime DEFAULT NULL,
  `order_date` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '订单日期',
  `seq_length` varchar(32) DEFAULT NULL COMMENT '序列长度',
  `gc` varchar(32) DEFAULT NULL COMMENT 'gc含量',
  `column_no` int(11) DEFAULT NULL COMMENT '柱号',
  `result` varchar(64) DEFAULT NULL COMMENT '结果',
  `update_status_node_id` varchar(64) DEFAULT NULL COMMENT '更新状态的节点ID',
  `state` int(11) DEFAULT NULL COMMENT '是否发货0-未发',
  `status` varchar(32) DEFAULT NULL COMMENT '状态',
  `remark` varchar(256) DEFAULT NULL COMMENT '备注',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=353 DEFAULT CHARSET=utf8 COMMENT='oligo pcr 版的item';

/*Table structure for table `operation_resources` */

DROP TABLE IF EXISTS `operation_resources`;

CREATE TABLE `operation_resources` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `operation_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.operations(operation_id)',
  `resource_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.resources(resource_id)',
  `work_group_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.work_groups(work_group_id)',
  `seq_no` int(11) DEFAULT NULL COMMENT 'sequence number',
  `quantity` decimal(11,5) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `fk_operation` (`operation_id`),
  KEY `fk_operation_resource` (`resource_id`),
  KEY `work_group_id` (`work_group_id`)
) ENGINE=InnoDB AUTO_INCREMENT=41774 DEFAULT CHARSET=utf8 COMMENT='the many-to-many  relationship between operation and resource';

/*Table structure for table `operations` */

DROP TABLE IF EXISTS `operations`;

CREATE TABLE `operations` (
  `operation_id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `name` varchar(100) DEFAULT NULL,
  `type` varchar(100) DEFAULT NULL COMMENT '服务的操作类型',
  `description` varchar(255) DEFAULT NULL,
  `work_center_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.work_centers(work_center_id)',
  `supervisor` int(11) DEFAULT NULL,
  `comment` text,
  `setup_time` int(11) DEFAULT NULL COMMENT 'setup time',
  `run_time_per_unit` decimal(11,3) DEFAULT NULL,
  `uom` varchar(10) DEFAULT NULL COMMENT 'for setup time and run time',
  `status` varchar(20) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`operation_id`),
  KEY `fk_wkc_opeartion` (`work_center_id`)
) ENGINE=InnoDB AUTO_INCREMENT=16029 DEFAULT CHARSET=utf8 COMMENT='operations';

/*Table structure for table `order_item_pending` */

DROP TABLE IF EXISTS `order_item_pending`;

CREATE TABLE `order_item_pending` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `order_item_id` int(11) NOT NULL COMMENT 'order_items主键',
  `order_number` varchar(10) NOT NULL COMMENT '订单号',
  `item_no` varchar(10) DEFAULT NULL COMMENT 'item no',
  `pending_by` int(11) DEFAULT NULL COMMENT 'pending 的操作人',
  `pending_date` datetime DEFAULT NULL COMMENT 'pending的时间',
  `unpending_by` int(11) DEFAULT NULL COMMENT '解pending的操作人',
  `unpending_date` datetime DEFAULT NULL COMMENT '解pending的时间',
  `pending_comment` varchar(500) DEFAULT NULL COMMENT 'pending的原因',
  `unpending_comment` varchar(500) DEFAULT NULL COMMENT '解pending的原因',
  `auto_unpending_date` datetime DEFAULT NULL COMMENT '自动解pending的时间',
  `up_order_no` varchar(10) DEFAULT NULL COMMENT '上游订单号',
  `status` varchar(20) DEFAULT NULL COMMENT 'pending/unpending',
  `created_by` int(11) NOT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modify_date` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00',
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=36 DEFAULT CHARSET=utf8 COMMENT='用于pending item的操作表 ';

/*Table structure for table `order_user_group` */

DROP TABLE IF EXISTS `order_user_group`;

CREATE TABLE `order_user_group` (
  `group_id` int(11) NOT NULL AUTO_INCREMENT,
  `group_name` varchar(100) NOT NULL,
  `parent_group` int(11) DEFAULT NULL COMMENT 'parent group id, hierarchy level',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL COMMENT 'refer to system.users(user_id)',
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL COMMENT 'refer to system.users(user_id)',
  `work_center_id` int(11) DEFAULT NULL,
  PRIMARY KEY (`group_id`)
) ENGINE=InnoDB AUTO_INCREMENT=284 DEFAULT CHARSET=utf8 COMMENT='Target user group for internal orders(order.target_user_group)';

/*Table structure for table `order_user_group_mapping` */

DROP TABLE IF EXISTS `order_user_group_mapping`;

CREATE TABLE `order_user_group_mapping` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) DEFAULT NULL COMMENT 'refer system.users.user_id',
  `group_id` int(11) DEFAULT NULL COMMENT 'reference order.order_user_group',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL COMMENT 'refer to system.users(user_id)',
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL COMMENT 'refer to system.users(user_id)',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=553 DEFAULT CHARSET=latin1 COMMENT='Relationship between users and internal order target user group';

/*Table structure for table `peptide_amino_acid` */

DROP TABLE IF EXISTS `peptide_amino_acid`;

CREATE TABLE `peptide_amino_acid` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `peptide_item_id` int(11) DEFAULT NULL COMMENT 'itemId',
  `position` int(11) DEFAULT NULL COMMENT '氨基酸位置',
  `amino_acid` varchar(64) DEFAULT NULL COMMENT '拆分后的氨基酸',
  `is_manual_add` varchar(1) DEFAULT NULL COMMENT '是否为生产过程新增的氨基酸',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=33561 DEFAULT CHARSET=utf8 COMMENT='多肽氨基酸表';

/*Table structure for table `peptide_assign_group_rules` */

DROP TABLE IF EXISTS `peptide_assign_group_rules`;

CREATE TABLE `peptide_assign_group_rules` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `work_group_id` int(11) NOT NULL,
  `group_type` varchar(10) NOT NULL,
  `condition` varchar(200) DEFAULT NULL,
  `cost` decimal(11,3) DEFAULT NULL COMMENT '分配的生产产值',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `work_group_id` (`work_group_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='peptide智能分单规则';

/*Table structure for table `peptide_assign_group_rules_condition` */

DROP TABLE IF EXISTS `peptide_assign_group_rules_condition`;

CREATE TABLE `peptide_assign_group_rules_condition` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `attr_key` varchar(30) NOT NULL,
  `value1` varchar(200) DEFAULT NULL,
  `value2` varchar(200) DEFAULT NULL,
  `created_by` int(11) NOT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  `attr_type` varchar(11) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='peptide智能分单规则条件';

/*Table structure for table `peptide_center_control_form` */

DROP TABLE IF EXISTS `peptide_center_control_form`;

CREATE TABLE `peptide_center_control_form` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `peptide_item_id` int(11) DEFAULT NULL COMMENT 'peptide_item_id',
  `synthesist_lot_no` varchar(255) DEFAULT NULL COMMENT '当前订单下唯一，和其它form关联',
  `center_control_result` varchar(10) DEFAULT NULL COMMENT '中控判断结果',
  `difficulty_analysis_option` varchar(10) DEFAULT NULL COMMENT '中控送纯化判断难度分析选项',
  `crude_product_analysis_time` varchar(10) DEFAULT NULL COMMENT '粗品分析时间',
  `mass_spectrometry_result_option` varchar(10) DEFAULT NULL COMMENT '质谱结果选项',
  `remark` varchar(500) DEFAULT NULL COMMENT 'remark',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=utf8 COMMENT='peptide中控单';

/*Table structure for table `peptide_cleavage_datas` */

DROP TABLE IF EXISTS `peptide_cleavage_datas`;

CREATE TABLE `peptide_cleavage_datas` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `order_no` int(11) NOT NULL COMMENT 'reference order.order_items(order_no)',
  `item_no` int(11) NOT NULL COMMENT 'reference order.order_items(item_no)',
  `lot_no` varchar(50) DEFAULT NULL COMMENT '合成组别-序号，例如：AS1-1',
  `syn_group` varchar(50) DEFAULT NULL COMMENT '合成组',
  `pur_group` varchar(50) DEFAULT NULL COMMENT '纯化组',
  `cut_method` varchar(100) DEFAULT NULL COMMENT '切割方式',
  `cleavage_ragement_dosage` varchar(50) DEFAULT NULL COMMENT '切割剂量',
  `tubes` int(11) DEFAULT NULL COMMENT '管数',
  `comments` text,
  `STATUS` varchar(10) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=115242 DEFAULT CHARSET=utf8 COMMENT='记录多肽部门合成组与切割组交接的切割订单信息';

/*Table structure for table `peptide_coupling_record` */

DROP TABLE IF EXISTS `peptide_coupling_record`;

CREATE TABLE `peptide_coupling_record` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `peptide_synthesist_form_id` int(11) DEFAULT NULL COMMENT 'peptide_synthesist_form_id',
  `amino_acid_id` int(11) DEFAULT NULL COMMENT 'amino_acid_id',
  `synthesist_lot_no` varchar(255) DEFAULT NULL COMMENT '当前订单下唯一，和其它form关联',
  `coupling` varchar(64) DEFAULT NULL COMMENT 'coupling',
  `coupling_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'coupling操作时间',
  `remark` varchar(1000) DEFAULT NULL COMMENT '备注',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=utf8 COMMENT='用于记录缩合试剂领用情况的表';

/*Table structure for table `peptide_doc` */

DROP TABLE IF EXISTS `peptide_doc`;

CREATE TABLE `peptide_doc` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `peptide_item_id` int(11) DEFAULT NULL,
  `doc_name` varchar(500) DEFAULT NULL,
  `doc_path` varchar(500) DEFAULT NULL,
  `doc_type` varchar(1000) DEFAULT NULL,
  `remark` varchar(1000) DEFAULT NULL COMMENT '备注',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8 COMMENT='peptide文档清单';

/*Table structure for table `peptide_item` */

DROP TABLE IF EXISTS `peptide_item`;

CREATE TABLE `peptide_item` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `wo_order_no` int(11) DEFAULT NULL COMMENT 'itemId',
  `order_number` varchar(10) DEFAULT NULL,
  `item_no` int(11) DEFAULT NULL,
  `order_item_id` int(11) DEFAULT NULL,
  `status` varchar(64) DEFAULT NULL COMMENT '状态',
  `pm` varchar(20) DEFAULT NULL COMMENT 'pI/Mw',
  `key_organization` char(1) DEFAULT NULL COMMENT '关键组织',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=3476 DEFAULT CHARSET=utf8 COMMENT='peptide_item表';

/*Table structure for table `peptide_material_receiving_record` */

DROP TABLE IF EXISTS `peptide_material_receiving_record`;

CREATE TABLE `peptide_material_receiving_record` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `peptide_synthesist_form_id` int(11) DEFAULT NULL COMMENT 'peptide_synthesist_form_id',
  `amino_acid_id` int(11) DEFAULT NULL COMMENT 'amino_acid_id',
  `synthesist_lot_no` varchar(255) DEFAULT NULL COMMENT '当前订单下唯一，和其它form关联',
  `coupling` varchar(64) DEFAULT NULL COMMENT 'coupling',
  `coupling_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'coupling操作时间',
  `pip` varchar(64) DEFAULT NULL COMMENT '20%Pip',
  `pip_time` varchar(64) DEFAULT NULL COMMENT '20%Pip操作时间',
  `reagent` varchar(64) DEFAULT NULL COMMENT '试剂',
  `reagent_amount` varchar(64) DEFAULT NULL COMMENT '用量',
  `remark` varchar(1000) DEFAULT NULL COMMENT '备注',
  `received_date` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '领用日期',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=9 DEFAULT CHARSET=utf8 COMMENT='记录氨基酸合成过程中的物料领用记录';

/*Table structure for table `peptide_material_requirement_record` */

DROP TABLE IF EXISTS `peptide_material_requirement_record`;

CREATE TABLE `peptide_material_requirement_record` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `peptide_synthesist_form_id` int(11) DEFAULT NULL COMMENT 'peptide_synthesist_form_id',
  `amino_acid_id` int(11) DEFAULT NULL COMMENT 'amino_acid_id',
  `synthesist_lot_no` varchar(255) DEFAULT NULL COMMENT '当前订单下唯一，和其它form关联',
  `meterial` varchar(64) DEFAULT NULL COMMENT '原料',
  `mmol` varchar(64) DEFAULT NULL COMMENT '需求mmol数',
  `weight` varchar(64) DEFAULT NULL COMMENT '质量(mg)',
  `required_date` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '需求日期',
  `remark` varchar(1000) DEFAULT NULL COMMENT '备注',
  `received_date` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '领用日期',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=23 DEFAULT CHARSET=utf8 COMMENT='记录氨基酸合成过程中的物料需求记录';

/*Table structure for table `peptide_opr_experiment_datas` */

DROP TABLE IF EXISTS `peptide_opr_experiment_datas`;

CREATE TABLE `peptide_opr_experiment_datas` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `wo_operation_id` int(11) NOT NULL COMMENT 'reference manufacturing.wo_operations(id)',
  `priority` varchar(30) DEFAULT NULL,
  `purify_group` varchar(50) DEFAULT NULL COMMENT '纯化组别',
  `purify_user` varchar(50) DEFAULT NULL COMMENT '纯化人员',
  `coarse_pro_purity` decimal(11,3) DEFAULT NULL,
  `this_synthesis_no` varchar(50) DEFAULT NULL,
  `last_synthesis_no` varchar(50) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `wo_operation_id` (`wo_operation_id`)
) ENGINE=InnoDB AUTO_INCREMENT=1751548 DEFAULT CHARSET=utf8 COMMENT='For peptide operation experiment datas ,the peptide operation is for specific operation of work order ';

/*Table structure for table `peptide_pip_record` */

DROP TABLE IF EXISTS `peptide_pip_record`;

CREATE TABLE `peptide_pip_record` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `peptide_synthesist_form_id` int(11) DEFAULT NULL COMMENT 'peptide_synthesist_form_id',
  `amino_acid_id` int(11) DEFAULT NULL COMMENT 'amino_acid_id',
  `synthesist_lot_no` varchar(255) DEFAULT NULL COMMENT '当前订单下唯一，和其它form关联',
  `pip` varchar(64) DEFAULT NULL COMMENT '20%Pip',
  `pip_time` varchar(64) DEFAULT NULL COMMENT '20%Pip操作时间',
  `remark` varchar(1000) DEFAULT NULL COMMENT '备注',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8 COMMENT=' 用于记录Pip领用情况的表';

/*Table structure for table `peptide_purification_form` */

DROP TABLE IF EXISTS `peptide_purification_form`;

CREATE TABLE `peptide_purification_form` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `peptide_item_id` int(11) DEFAULT NULL COMMENT 'peptide_item_id',
  `synthesist_lot_no` varchar(255) DEFAULT NULL COMMENT '当前订单下唯一，和其它form关联',
  `preparative_column` varchar(10) DEFAULT NULL COMMENT '制备柱',
  `preparative_column_remark` varchar(500) DEFAULT NULL COMMENT '制备柱remark',
  `mobile_phase` varchar(10) DEFAULT NULL COMMENT '流动相',
  `mobile_phase_remark` varchar(500) DEFAULT NULL COMMENT '流动相remark',
  `preparation_gradient` varchar(10) DEFAULT NULL COMMENT '制备梯度',
  `is_color_decoration` varchar(10) DEFAULT NULL COMMENT '是否有颜色装饰',
  `is_easy_oxidized` varchar(10) DEFAULT NULL COMMENT '是否易氧化',
  `remark` varchar(500) DEFAULT NULL COMMENT 'remark',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8 COMMENT='peptide纯化单';

/*Table structure for table `peptide_qa_form` */

DROP TABLE IF EXISTS `peptide_qa_form`;

CREATE TABLE `peptide_qa_form` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `peptide_item_id` int(11) DEFAULT NULL COMMENT 'peptide_item_id',
  `synthesist_lot_no` varchar(255) DEFAULT NULL COMMENT '当前订单下唯一，和其它form关联',
  `delivering_amount` varchar(10) DEFAULT NULL COMMENT '发货量',
  `delivery_characteristics` varchar(10) DEFAULT NULL COMMENT '发货性状',
  `inventory_quantity` varchar(10) DEFAULT NULL COMMENT '库存量',
  `is_release` varchar(10) DEFAULT NULL COMMENT '是否放行',
  `remark` varchar(500) DEFAULT NULL COMMENT 'remark',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8 COMMENT='peptide QA放行单';

/*Table structure for table `peptide_qc_form` */

DROP TABLE IF EXISTS `peptide_qc_form`;

CREATE TABLE `peptide_qc_form` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `peptide_item_id` int(11) DEFAULT NULL COMMENT 'itemId',
  `synthesist_lot_no` varchar(255) DEFAULT NULL COMMENT '当前订单下唯一，和其它form关联',
  `qc_detection_purity` varchar(10) DEFAULT NULL COMMENT 'QC检测纯度',
  `qc_detection_mw` varchar(10) DEFAULT NULL COMMENT 'QC检测MW',
  `recommended_solvent` varchar(10) DEFAULT NULL COMMENT '建议溶剂',
  `measured_molecular_weight` varchar(10) DEFAULT NULL COMMENT '实测分子量',
  `measured_purity` varchar(10) DEFAULT NULL COMMENT '实测纯度',
  `qc_judgment_result` varchar(10) DEFAULT NULL COMMENT 'QC判断结果',
  `remark` varchar(500) DEFAULT NULL COMMENT 'remark',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8 COMMENT='peptide_QC检测单';

/*Table structure for table `peptide_synthesist_form` */

DROP TABLE IF EXISTS `peptide_synthesist_form`;

CREATE TABLE `peptide_synthesist_form` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `peptide_item_id` int(11) DEFAULT NULL COMMENT 'peptide_item_id',
  `process_instance_id` varchar(64) DEFAULT NULL COMMENT '流程实例id',
  `synthesist_lot_no` varchar(255) DEFAULT NULL COMMENT '当前订单下唯一，和其它form关联',
  `instrument_no` varchar(255) DEFAULT NULL COMMENT '多肽合成仪的编号',
  `column_no` varchar(10) DEFAULT NULL COMMENT '多肽合成仪中的孔位',
  `cutting_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '切割日期',
  `cutting_reagent` varchar(255) DEFAULT NULL COMMENT '切割试剂',
  `cutting_lot_no` varchar(10) DEFAULT NULL COMMENT '切割批次',
  `cutting_reagent_amount` varchar(10) DEFAULT NULL COMMENT '切割试剂量',
  `tube_number` varchar(10) DEFAULT NULL COMMENT '管数',
  `cutting_group` varchar(10) DEFAULT NULL COMMENT '班组',
  `centrifuge_specification` varchar(10) DEFAULT NULL COMMENT '离心机规格',
  `is_avoid_light` varchar(10) DEFAULT NULL COMMENT '是否避光',
  `resin_type` varchar(10) DEFAULT NULL COMMENT '树脂类型',
  `resin_volume` varchar(10) DEFAULT NULL COMMENT '树脂量',
  `substituting_degree` varchar(10) DEFAULT NULL COMMENT '取代度',
  `function` varchar(10) DEFAULT NULL COMMENT '功能',
  `weight` varchar(10) DEFAULT NULL COMMENT '重量',
  `purity` varchar(10) DEFAULT NULL COMMENT '纯度',
  `decorate` varchar(10) DEFAULT NULL COMMENT '修饰',
  `remark` varchar(1000) DEFAULT NULL COMMENT '备注',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=20 DEFAULT CHARSET=utf8 COMMENT='peptide合成信息表';

/*Table structure for table `peptide_type_data` */

DROP TABLE IF EXISTS `peptide_type_data`;

CREATE TABLE `peptide_type_data` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `type` varchar(64) DEFAULT NULL,
  `name` varchar(64) DEFAULT NULL,
  `full_name` varchar(200) DEFAULT NULL,
  `remark` varchar(500) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=72 DEFAULT CHARSET=utf8 COMMENT='多肽数据字典表';

/*Table structure for table `peptide_weighing_form` */

DROP TABLE IF EXISTS `peptide_weighing_form`;

CREATE TABLE `peptide_weighing_form` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `peptide_item_id` int(11) DEFAULT NULL COMMENT 'peptide_item_id',
  `synthesist_lot_no` varchar(255) DEFAULT NULL COMMENT '当前订单下唯一，和其它form关联',
  `weighing_record` varchar(10) DEFAULT NULL COMMENT '称量记录',
  `sample_characteristics` varchar(10) DEFAULT NULL COMMENT '样品性状',
  `remark` varchar(500) DEFAULT NULL COMMENT 'remark',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8 COMMENT='peptide称量分装单';

/*Table structure for table `production_status_mapping` */

DROP TABLE IF EXISTS `production_status_mapping`;

CREATE TABLE `production_status_mapping` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `work_center_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.work_centers(work_center_id)',
  `catalog_no` varchar(25) DEFAULT NULL,
  `production_status` varchar(100) DEFAULT NULL COMMENT 'manufacturing status',
  `custom_production_status` varchar(100) DEFAULT NULL COMMENT 'status that customer can see',
  `description` varchar(250) DEFAULT NULL,
  `status` varchar(20) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  `delay_days` int(11) DEFAULT NULL COMMENT '延后天数',
  PRIMARY KEY (`id`),
  KEY `work_center_id` (`work_center_id`)
) ENGINE=InnoDB AUTO_INCREMENT=8851 DEFAULT CHARSET=utf8 COMMENT='工单的生产状态与公司页面显示状态之间对应的关系';

/*Table structure for table `protein_cell_recovery_passage` */

DROP TABLE IF EXISTS `protein_cell_recovery_passage`;

CREATE TABLE `protein_cell_recovery_passage` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `host_cell_line` varchar(64) DEFAULT NULL COMMENT 'Host cell line',
  `recovery_time` varchar(64) DEFAULT NULL COMMENT '复苏时间  ',
  `recovery_count` varchar(64) DEFAULT NULL COMMENT '复苏支数',
  `count_date` varchar(64) DEFAULT NULL COMMENT '计数日期',
  `volume_number` varchar(64) DEFAULT NULL COMMENT '培养体积和编号',
  `viable_cell_density` varchar(64) DEFAULT NULL COMMENT '活细胞密度(x106cells/ml)',
  `vitality` varchar(64) DEFAULT NULL COMMENT '活力（%）',
  `doubling_time` varchar(64) DEFAULT NULL COMMENT '倍增时间 （h）',
  `shaking_speed` varchar(64) DEFAULT NULL COMMENT '摇床转速(rpm)\n            ',
  `passage_days` varchar(64) DEFAULT NULL COMMENT '传代天数',
  `is_medium_check` varchar(64) DEFAULT NULL COMMENT '培养基是否check',
  `is_for_transfection` varchar(64) DEFAULT NULL COMMENT '是否用于转染',
  `order_id_for_transfection` varchar(64) DEFAULT NULL COMMENT '需要转染的订单号',
  `status` varchar(64) DEFAULT NULL COMMENT '当前步骤',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=5 DEFAULT CHARSET=utf8 COMMENT='细胞复苏及传代表单';

/*Table structure for table `protein_common_manage_info` */

DROP TABLE IF EXISTS `protein_common_manage_info`;

CREATE TABLE `protein_common_manage_info` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `protein_item_id` int(11) DEFAULT NULL COMMENT 'peptide_item_id',
  `client` varchar(64) DEFAULT NULL,
  `order_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `sch_complete_date` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00',
  `sub_order_id` varchar(64) DEFAULT NULL,
  `pm` varchar(64) DEFAULT NULL,
  `tprice` varchar(64) DEFAULT NULL,
  `cat_no` varchar(64) DEFAULT NULL,
  `big_pm` varchar(64) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/*Table structure for table `protein_common_manufacturing` */

DROP TABLE IF EXISTS `protein_common_manufacturing`;

CREATE TABLE `protein_common_manufacturing` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `protein_item_id` int(11) DEFAULT NULL COMMENT 'peptide_item_id',
  `process_instance_id` varchar(64) DEFAULT NULL COMMENT '流程实例id',
  `lot_no` varchar(64) DEFAULT NULL,
  `starting_material` varchar(64) DEFAULT NULL,
  `ab_protein` varchar(64) DEFAULT NULL,
  `host_cell_line` varchar(64) DEFAULT NULL,
  `sup_cell` varchar(64) DEFAULT NULL,
  `harvest` varchar(64) DEFAULT NULL,
  `scale_ml` varchar(64) DEFAULT NULL,
  `tag_isotype` varchar(64) DEFAULT NULL,
  `purification` varchar(64) DEFAULT NULL,
  `cal_m_w_kda` varchar(64) DEFAULT NULL,
  `pi` varchar(64) DEFAULT NULL,
  `extinction_coefficient` varchar(64) DEFAULT NULL,
  `analysis` varchar(500) DEFAULT NULL COMMENT 'analysis',
  `deliverables` varchar(500) DEFAULT NULL COMMENT 'deliverables',
  `note` varchar(1000) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  `workflow_type` varchar(64) DEFAULT NULL COMMENT '流程类型',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=49 DEFAULT CHARSET=utf8 COMMENT='protein公共生产信息';

/*Table structure for table `protein_doc` */

DROP TABLE IF EXISTS `protein_doc`;

CREATE TABLE `protein_doc` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `protein_item_id` int(11) DEFAULT NULL,
  `doc_name` varchar(500) DEFAULT NULL,
  `doc_path` varchar(500) DEFAULT NULL,
  `doc_type` varchar(1000) DEFAULT NULL,
  `remark` varchar(1000) DEFAULT NULL COMMENT '备注',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=14 DEFAULT CHARSET=utf8 COMMENT='protein文档清单';

/*Table structure for table `protein_gene_form` */

DROP TABLE IF EXISTS `protein_gene_form`;

CREATE TABLE `protein_gene_form` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `protein_item_id` int(11) DEFAULT NULL COMMENT 'peptide_item_id',
  `gene_catalog_no` varchar(64) DEFAULT NULL,
  `gene_order_number` varchar(64) DEFAULT NULL,
  `gene_item_no` varchar(64) DEFAULT NULL,
  `order_description` varchar(200) DEFAULT NULL COMMENT 'order_description',
  `vector_name` varchar(512) DEFAULT NULL COMMENT '链接MES系统基因订单中对应item的Vector name',
  `ship_or_transfection` varchar(64) DEFAULT NULL COMMENT '单选，如果为发货质粒，自动连接到QC送检单发货质粒处；如果为转染订单，自动连接至对应suborder订单转染信息的Gene Order处',
  `gene_order_confirmed_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '链接MES系统基因订单订单确认日期',
  `expected_receive_date` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '手动选择时间',
  `quantity` varchar(64) DEFAULT NULL COMMENT '链接MES系统基因订单订单质粒量',
  `cost` varchar(64) DEFAULT NULL COMMENT '链接MES系统基因订单订单tprice',
  `received_date` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '收到质粒则更新当天日期',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=10 DEFAULT CHARSET=utf8 COMMENT='protein gene信息表';

/*Table structure for table `protein_item` */

DROP TABLE IF EXISTS `protein_item`;

CREATE TABLE `protein_item` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `wo_order_no` int(11) DEFAULT NULL COMMENT 'itemId',
  `order_number` varchar(10) DEFAULT NULL,
  `item_no` int(11) DEFAULT NULL,
  `order_item_id` int(11) DEFAULT NULL,
  `status` varchar(64) DEFAULT NULL COMMENT '状态',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  `bigpm` varchar(64) DEFAULT NULL COMMENT '公共管理信息中的大PM',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=57 DEFAULT CHARSET=utf8 COMMENT='protein_item表';

/*Table structure for table `protein_plasmid_receive_form` */

DROP TABLE IF EXISTS `protein_plasmid_receive_form`;

CREATE TABLE `protein_plasmid_receive_form` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `protein_item_id` int(11) DEFAULT NULL COMMENT 'peptide_item_id',
  `gene_order_number` varchar(64) DEFAULT NULL,
  `gene_item_no` varchar(64) DEFAULT NULL,
  `received_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '收到质粒更新当前时间',
  `plasmid_concentration` varchar(64) DEFAULT NULL COMMENT '质粒浓度',
  `pack_way` varchar(64) DEFAULT NULL COMMENT '分装方式',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8 COMMENT='protein质粒接收表';

/*Table structure for table `protein_purification_form` */

DROP TABLE IF EXISTS `protein_purification_form`;

CREATE TABLE `protein_purification_form` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `protein_item_id` int(11) DEFAULT NULL COMMENT 'protein_item_id',
  `lot_no` varchar(255) DEFAULT NULL COMMENT '当前订单下唯一，和其它form关联',
  `estimated_expresion_level` varchar(500) DEFAULT NULL COMMENT 'Estimated Expresion Level(mg/L)',
  `resin` varchar(255) DEFAULT NULL COMMENT '纯化柱',
  `resin_code` varchar(64) DEFAULT NULL COMMENT '编号',
  `binding_buffer1` varchar(64) DEFAULT NULL COMMENT 'Binding Buffer 1',
  `scale` varchar(64) DEFAULT NULL COMMENT 'Scale(ml)',
  `centrifuge` varchar(64) DEFAULT NULL COMMENT '离心机',
  `centrifuge_time` varchar(64) DEFAULT NULL COMMENT '时间',
  `centrifuge_speed` varchar(64) DEFAULT NULL COMMENT '转速',
  `filter_type` varchar(64) DEFAULT NULL COMMENT '滤膜型号',
  `sample_ph` varchar(64) DEFAULT NULL COMMENT '样品pH',
  `sample_adjustment_reagent` varchar(64) DEFAULT NULL COMMENT '样品调整试剂',
  `reagent_lot_no` varchar(64) DEFAULT NULL COMMENT '从实际表中选择',
  `sample_adjustment_ph` varchar(64) DEFAULT NULL COMMENT '样品调整后pH',
  `binding_buffer1_no_for11` varchar(64) DEFAULT NULL COMMENT '流程11.柱子准备Binding Buffer 1批号',
  `binding_buffer1_for17` varchar(64) DEFAULT NULL COMMENT '流程17.平衡上样洗脱  表格1bindingBuffer1',
  `binding_buffer1_no_for17` varchar(64) DEFAULT NULL COMMENT '流程17.平衡上样洗脱  表格1bindingBuffer1批号',
  `elution_buffer2` varchar(64) DEFAULT NULL COMMENT 'Elution buffer 2',
  `elution_buffer2_no` varchar(64) DEFAULT NULL COMMENT 'Elution buffer 2批号',
  `neutral_buffer3` varchar(64) DEFAULT NULL COMMENT 'Neutral buffer 3',
  `neutral_buffer3_no` varchar(64) DEFAULT NULL COMMENT 'Neutral buffer 3批号',
  `instrument` varchar(64) DEFAULT NULL COMMENT '流程17.平衡上样洗脱  表格1仪器',
  `elution_bulk` varchar(64) DEFAULT NULL COMMENT '18.样品合并 洗脱体积(ml)',
  `hang_pillar_check` varchar(64) DEFAULT NULL COMMENT '挂柱情况',
  `desalt_pillar` varchar(64) DEFAULT NULL COMMENT '脱盐柱',
  `desalt_pillar_no` varchar(64) DEFAULT NULL COMMENT '脱盐柱编号',
  `storage_buffer4` varchar(64) DEFAULT NULL COMMENT 'Storage buffer 4',
  `storage_buffer4_no` varchar(64) DEFAULT NULL COMMENT 'Storage buffer 4编号',
  `desalt_estimate_bulk` varchar(64) DEFAULT NULL COMMENT '脱盐后预估体积(ml)',
  `desalt_estimate_bulk_instrument` varchar(64) DEFAULT NULL COMMENT '脱盐后预估体积(ml)仪器',
  `conc_detection_method` varchar(64) DEFAULT NULL COMMENT 'Conc.detection method',
  `conc` decimal(10,2) DEFAULT NULL COMMENT 'Conc.(mg/ml)',
  `purity_by_sdspage` decimal(10,2) DEFAULT NULL COMMENT 'Purity by SDS-PAGE(%)',
  `purity_by_hplc` decimal(10,2) DEFAULT NULL COMMENT 'Purity by HPLC (%)',
  `endotoxin_test_method` varchar(64) DEFAULT NULL COMMENT 'Endotoxin测试方法',
  `endotoxin_level` varchar(64) DEFAULT NULL COMMENT 'Endotoxin Level(EU/ml)',
  `endotoxin` varchar(64) DEFAULT NULL COMMENT 'Endotoxin (EU/mg)',
  `aliquot` varchar(64) DEFAULT NULL COMMENT 'Aliquot(ml)',
  `total_aliquot_kind` varchar(64) DEFAULT NULL COMMENT 'Total Aliquot规格：数字 ( 种 )',
  `total_aliquot_remainder_num1` varchar(64) DEFAULT NULL COMMENT 'Total Aliquot规格1数量(预留)',
  `total_aliquot_remainder_capacity1` decimal(10,2) DEFAULT NULL COMMENT 'Total Aliquot规格1容量(预留)',
  `total_aliquot_remainder_num2` varchar(64) DEFAULT NULL COMMENT 'Total Aliquot规格2数量(预留)',
  `total_aliquot_remainder_capacity2` decimal(10,2) DEFAULT NULL COMMENT 'Total Aliquot规格2容量(预留)',
  `total_aliquot_remainder_num3` varchar(64) DEFAULT NULL COMMENT 'Total Aliquot规格3数量(预留)',
  `total_aliquot_remainder_capacity3` decimal(10,2) DEFAULT NULL COMMENT 'Total Aliquot规格3容量(预留)',
  `total_aliquot_remainder_num4` varchar(64) DEFAULT NULL COMMENT 'Total Aliquot规格4数量(预留)',
  `total_aliquot_remainder_capacity4` decimal(10,2) DEFAULT NULL COMMENT 'Total Aliquot规格4容量(预留)',
  `total_aliquot_remainder_num5` varchar(64) DEFAULT NULL COMMENT 'Total Aliquot规格5数量(预留)',
  `total_aliquot_remainder_capacity5` decimal(10,2) DEFAULT NULL COMMENT 'Total Aliquot规格5容量(预留)',
  `total_aliquot_num1` varchar(64) DEFAULT NULL COMMENT 'Total Aliquot规格1数量',
  `total_aliquot_capacity1` decimal(10,2) DEFAULT NULL COMMENT 'Total Aliquot规格1容量',
  `total_aliquot_num2` varchar(64) DEFAULT NULL COMMENT 'Total Aliquot规格2数量',
  `total_aliquot_capacity2` decimal(10,2) DEFAULT NULL COMMENT 'Total Aliquot规格2容量',
  `total_aliquot_num3` varchar(64) DEFAULT NULL COMMENT 'Total Aliquot规格3数量',
  `total_aliquot_capacity3` decimal(10,2) DEFAULT NULL COMMENT 'Total Aliquot规格3容量',
  `total_aliquot_num4` varchar(64) DEFAULT NULL COMMENT 'Total Aliquot规格4数量',
  `total_aliquot_capacity4` decimal(10,2) DEFAULT NULL COMMENT 'Total Aliquot规格4容量',
  `total_aliquot_num5` varchar(64) DEFAULT NULL COMMENT 'Total Aliquot规格5数量',
  `total_aliquot_capacity5` decimal(10,2) DEFAULT NULL COMMENT 'Total Aliquot规格5容量',
  `total_aliquot_other_num` varchar(64) DEFAULT NULL COMMENT 'Total Aliquot规格数量(不合格)',
  `total_aliquot_other_capacity` decimal(10,2) DEFAULT NULL COMMENT 'Total Aliquot规格容量(不合格)',
  `endotoxin5` decimal(10,2) DEFAULT NULL COMMENT '内毒5',
  `endotoxin4` decimal(10,2) DEFAULT NULL COMMENT '内毒4',
  `endotoxin3` decimal(10,2) DEFAULT NULL COMMENT '内毒3',
  `endotoxin2` decimal(10,2) DEFAULT NULL COMMENT '内毒2',
  `endotoxin1` decimal(10,2) DEFAULT NULL COMMENT '内毒1',
  `purity5` decimal(10,2) DEFAULT NULL COMMENT '纯度5',
  `purity4` decimal(10,2) DEFAULT NULL COMMENT '纯度4',
  `purity3` decimal(10,2) DEFAULT NULL COMMENT '纯度3',
  `purity2` decimal(10,2) DEFAULT NULL COMMENT '纯度2',
  `purity1` decimal(10,2) DEFAULT NULL COMMENT '纯度1',
  `conc5` decimal(10,2) DEFAULT NULL COMMENT '浓度5',
  `conc4` decimal(10,2) DEFAULT NULL COMMENT '浓度4',
  `conc3` decimal(10,2) DEFAULT NULL COMMENT '浓度3',
  `conc2` decimal(10,2) DEFAULT NULL COMMENT '浓度2',
  `conc1` decimal(10,2) DEFAULT NULL COMMENT '浓度1',
  `total_aliquot` varchar(64) DEFAULT NULL COMMENT 'Total aliquot(ml)',
  `total_amount` varchar(64) DEFAULT NULL COMMENT 'Total Amount(mg)',
  `delivery_aliquot_capacity1` decimal(10,2) DEFAULT NULL COMMENT '交付规格1容量',
  `delivery_aliquot_capacity2` decimal(10,2) DEFAULT NULL COMMENT '交付规格2容量',
  `delivery_aliquot_capacity3` decimal(10,2) DEFAULT NULL COMMENT '交付规格3容量',
  `delivery_aliquot_capacity4` decimal(10,2) DEFAULT NULL COMMENT '交付规格4容量',
  `delivery_aliquot_capacity5` decimal(10,2) DEFAULT NULL COMMENT '交付规格5容量',
  `delivery_aliquot_num1` varchar(64) DEFAULT NULL COMMENT '交付规格1数量',
  `delivery_aliquot_num2` varchar(64) DEFAULT NULL COMMENT '交付规格2数量',
  `delivery_aliquot_num3` varchar(64) DEFAULT NULL COMMENT '交付规格3数量',
  `delivery_aliquot_num4` varchar(64) DEFAULT NULL COMMENT '交付规格4数量',
  `delivery_aliquot_num5` varchar(64) DEFAULT NULL COMMENT '交付规格5数量',
  `delivery_amount` varchar(64) DEFAULT NULL COMMENT 'Delivery Amount(mg)',
  `delivery_aliquot` decimal(10,2) DEFAULT NULL COMMENT 'Delivery aliquot (ml)',
  `expression_level2` varchar(64) DEFAULT NULL COMMENT 'Expression Level (mg/L)',
  `comments` varchar(64) DEFAULT NULL COMMENT 'Comments',
  `endotoxin_kind_num` varchar(64) DEFAULT NULL COMMENT 'endotoxin种类数',
  `purity_kind_num` varchar(64) DEFAULT NULL COMMENT 'purity种类数',
  `conc_kind_num` varchar(64) DEFAULT NULL COMMENT 'conc种类数',
  `upper_sample_speed` varchar(64) DEFAULT NULL COMMENT '上样流速(ml/min)',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  `protein_type1` varchar(64) DEFAULT NULL COMMENT '蛋白类型1',
  `protein_type2` varchar(64) DEFAULT NULL COMMENT '蛋白类型2',
  `protein_type3` varchar(64) DEFAULT NULL COMMENT '蛋白类型3',
  `protein_type4` varchar(64) DEFAULT NULL COMMENT '蛋白类型4',
  `protein_type5` varchar(64) DEFAULT NULL COMMENT '蛋白类型5',
  `protein_place1` varchar(64) DEFAULT NULL COMMENT '蛋白位置1',
  `protein_place2` varchar(64) DEFAULT NULL COMMENT '蛋白位置2',
  `protein_place3` varchar(64) DEFAULT NULL COMMENT '蛋白位置3',
  `protein_place4` varchar(64) DEFAULT NULL COMMENT '蛋白位置4',
  `protein_place5` varchar(64) DEFAULT NULL COMMENT '蛋白位置5',
  `description1` varchar(512) DEFAULT NULL COMMENT '备注1',
  `description2` varchar(512) DEFAULT NULL COMMENT '备注2',
  `description3` varchar(512) DEFAULT NULL COMMENT '备注3',
  `description4` varchar(512) DEFAULT NULL COMMENT '备注4',
  `description5` varchar(512) DEFAULT NULL COMMENT '备注5',
  `package_no1` varchar(64) DEFAULT NULL COMMENT '包装编号1',
  `package_no2` varchar(64) DEFAULT NULL COMMENT '包装编号2',
  `package_no3` varchar(64) DEFAULT NULL COMMENT '包装编号3',
  `package_no4` varchar(64) DEFAULT NULL COMMENT '包装编号4',
  `package_no5` varchar(64) DEFAULT NULL COMMENT '包装编号5',
  `package_status1` varchar(64) DEFAULT NULL COMMENT '包装状态1',
  `package_status2` varchar(64) DEFAULT NULL COMMENT '包装状态2',
  `package_status3` varchar(64) DEFAULT NULL COMMENT '包装状态3',
  `package_status4` varchar(64) DEFAULT NULL COMMENT '包装状态4',
  `package_status5` varchar(64) DEFAULT NULL COMMENT '包装状态5',
  `sample_adjustment_reagent_no` varchar(128) DEFAULT NULL COMMENT '样品管理编号',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=40 DEFAULT CHARSET=utf8 COMMENT='protein纯化信息表';

/*Table structure for table `protein_qc_form` */

DROP TABLE IF EXISTS `protein_qc_form`;

CREATE TABLE `protein_qc_form` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `lot_no` varchar(64) DEFAULT NULL COMMENT 'lot_no',
  `protein_item_id` int(11) DEFAULT NULL COMMENT 'protein_item_id',
  `conc_detection_method` varchar(255) DEFAULT NULL COMMENT 'Conc.detection method',
  `extinction_coefficient` varchar(64) DEFAULT NULL COMMENT 'Extinction coefficient',
  `od` varchar(64) DEFAULT NULL COMMENT 'OD值',
  `conc` varchar(128) DEFAULT NULL,
  `purity_by_sds_page` varchar(128) DEFAULT NULL,
  `purity_by_sec_hplc` varchar(128) DEFAULT NULL,
  `endotoxin_test` varchar(64) DEFAULT NULL COMMENT 'Endotoxin测试方法',
  `endotoxin_level` varchar(64) DEFAULT NULL COMMENT 'Endotoxin Level(EU/ml)',
  `endotoxin` varchar(1000) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8 COMMENT='protein QC表单';

/*Table structure for table `protein_reagent` */

DROP TABLE IF EXISTS `protein_reagent`;

CREATE TABLE `protein_reagent` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `solution_name` varchar(64) DEFAULT NULL COMMENT '溶液名称',
  `preparation_lot_no` varchar(64) DEFAULT NULL COMMENT '配制批号',
  `final_volume` varchar(64) DEFAULT NULL COMMENT '终体积',
  `component_mother_liquor` varchar(64) DEFAULT NULL COMMENT '组分/母液',
  `supplier` varchar(64) DEFAULT NULL COMMENT '厂家',
  `specification` varchar(64) DEFAULT NULL COMMENT '规格',
  `weighing_quantity` varchar(64) DEFAULT NULL COMMENT '称取量',
  `final_concentration` varchar(64) DEFAULT NULL COMMENT '终浓度',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  `flag` int(1) DEFAULT NULL COMMENT '删除标记',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=25 DEFAULT CHARSET=utf8 COMMENT='蛋白试剂表';

/*Table structure for table `protein_transfection_form` */

DROP TABLE IF EXISTS `protein_transfection_form`;

CREATE TABLE `protein_transfection_form` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `protein_item_id` int(11) DEFAULT NULL COMMENT 'peptide_item_id',
  `lot_no` varchar(255) DEFAULT NULL COMMENT '当前订单下唯一，和其它form关联',
  `expression_cycle` int(11) DEFAULT NULL COMMENT 'expression_cycle',
  `detection_harvest` varchar(255) DEFAULT NULL COMMENT 'detection_harvest',
  `transfection_plasmid_received_date` varchar(255) DEFAULT NULL COMMENT 'transfection_plasmid_received_date',
  `gene_order_id` varchar(64) DEFAULT NULL,
  `transfect_method_other_value` varchar(64) DEFAULT NULL,
  `transfect_method` varchar(64) DEFAULT NULL,
  `host_cell_line` varchar(64) DEFAULT NULL,
  `scale_ml` varchar(64) DEFAULT NULL,
  `note` varchar(1000) DEFAULT NULL,
  `remark` varchar(1000) DEFAULT NULL COMMENT '备注',
  `cell_density` varchar(64) DEFAULT NULL COMMENT '活细胞密度(x106cells/ml)',
  `vitality` varchar(64) DEFAULT NULL COMMENT '活力（%）',
  `transfection_buffer_fluid_kind_no` varchar(64) DEFAULT NULL COMMENT '转染缓冲液 批号',
  `transfection_buffer_fluid_kind` varchar(64) DEFAULT NULL COMMENT '转染缓冲液 种类',
  `transfection_reagent_kind` varchar(64) DEFAULT NULL COMMENT '转染试剂种类',
  `transfection_reagent_kind_no` varchar(64) DEFAULT NULL COMMENT '转染试剂种类批号',
  `plasmid_whether_filtration` varchar(64) DEFAULT NULL COMMENT '质粒是否过滤',
  `plasmid_add_amount` varchar(64) DEFAULT NULL COMMENT '质粒添加的量（ug）',
  `plasmid_concentration` varchar(64) DEFAULT NULL COMMENT '质粒浓度（ug/ul）',
  `plasmid_add_bulk` varchar(64) DEFAULT NULL COMMENT '质粒添加的体积（ul）',
  `transfection_reagent_attenuation_bulk` varchar(64) DEFAULT NULL COMMENT '转染试剂稀释体积(ml)',
  `plasmid_attenuation_bulk` varchar(64) DEFAULT NULL COMMENT '质粒稀释体积(ml)',
  `transfection_reagent_bulk` varchar(64) DEFAULT NULL COMMENT '转染试剂体积(ml)',
  `mingle_wait_time_for_transfection_first` varchar(64) DEFAULT NULL COMMENT '（一次转染）混合等待时间(min)',
  `mingle_wait_time_for_transfection_second` varchar(64) DEFAULT NULL COMMENT '（二次转染）混合等待时间(min)',
  `day1orday2_additive` varchar(64) DEFAULT NULL COMMENT 'day1或day2试剂添加物',
  `day1orday2_additive_no` varchar(64) DEFAULT NULL COMMENT 'day1或day2试剂添加物批号',
  `day1orday2_additive_bulk` varchar(64) DEFAULT NULL COMMENT 'day1或day2试剂添加物体积',
  `day5_additive_bulk` varchar(64) DEFAULT NULL COMMENT 'day5添加物及体积',
  `day1orday2_a_bulk` varchar(64) DEFAULT NULL COMMENT 'day1或day2试剂添加物体积',
  `transfection_after_living_cell_aensity` varchar(64) DEFAULT NULL COMMENT '转染后活细胞密度(×106  cells/mL)',
  `transfection_after_vitality` varchar(64) DEFAULT NULL COMMENT '转染后活力（%）',
  `day5_whether_out_sample` varchar(64) DEFAULT NULL COMMENT 'day5是否出样',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=5 DEFAULT CHARSET=utf8 COMMENT='protein转染信息表';

/*Table structure for table `qa_clerks` */

DROP TABLE IF EXISTS `qa_clerks`;

CREATE TABLE `qa_clerks` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `user_id` int(11) DEFAULT NULL COMMENT 'reference system.users(user_id)',
  `supervisor` int(11) DEFAULT NULL,
  `group_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.qa_groups(group_id)',
  `comment` varchar(250) DEFAULT NULL,
  `status` varchar(20) NOT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `group_id` (`group_id`),
  KEY `user_id` (`user_id`)
) ENGINE=InnoDB AUTO_INCREMENT=119 DEFAULT CHARSET=utf8 COMMENT='Quality control personnels and they are assigned to groups';

/*Table structure for table `qa_group_assigned` */

DROP TABLE IF EXISTS `qa_group_assigned`;

CREATE TABLE `qa_group_assigned` (
  `id` smallint(6) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `item_type` varchar(20) DEFAULT NULL COMMENT 'product or service',
  `cls_id` tinyint(4) DEFAULT NULL COMMENT 'classification of product or service',
  `qa_group_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.qa_groups(qa_group_id)',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `qa_group_id` (`qa_group_id`)
) ENGINE=InnoDB AUTO_INCREMENT=325 DEFAULT CHARSET=utf8 COMMENT='Which group is assigned to what types of service or product';

/*Table structure for table `qa_groups` */

DROP TABLE IF EXISTS `qa_groups`;

CREATE TABLE `qa_groups` (
  `group_id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `group_name` varchar(50) NOT NULL,
  `description` varchar(250) DEFAULT NULL,
  `group_function` varchar(50) DEFAULT NULL COMMENT 'qa or qc',
  `supervisor` int(11) DEFAULT NULL,
  `status` varchar(20) NOT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`group_id`)
) ENGINE=InnoDB AUTO_INCREMENT=29 DEFAULT CHARSET=utf8 COMMENT='quality control groups';

/*Table structure for table `resources` */

DROP TABLE IF EXISTS `resources`;

CREATE TABLE `resources` (
  `resource_id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `resource_no` varchar(50) DEFAULT NULL COMMENT 'epicor',
  `name` varchar(100) NOT NULL,
  `description` varchar(255) DEFAULT NULL,
  `group` varchar(50) DEFAULT NULL COMMENT 'Person,Equipment,Component,Other',
  `cost` decimal(11,5) DEFAULT NULL,
  `cost_basis` varchar(50) DEFAULT NULL COMMENT 'Per Item/Per Batch',
  `currency` varchar(3) DEFAULT NULL,
  `uom` varchar(10) DEFAULT NULL,
  `status` varchar(20) DEFAULT NULL,
  `work_center_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.work_centers(work_center_id)',
  `user_dept` int(11) DEFAULT NULL COMMENT 'reference system.departments(dept_id)',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`resource_id`)
) ENGINE=InnoDB AUTO_INCREMENT=1780 DEFAULT CHARSET=utf8 COMMENT='生产工单需要的资源';

/*Table structure for table `routing_operations` */

DROP TABLE IF EXISTS `routing_operations`;

CREATE TABLE `routing_operations` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `routing_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.routings(routing_id)',
  `operation_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.operations(operation_id)',
  `seq_no` int(11) DEFAULT NULL COMMENT 'seqence number',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `fk_routine_operation` (`operation_id`),
  KEY `fk_routing` (`routing_id`)
) ENGINE=InnoDB AUTO_INCREMENT=20309 DEFAULT CHARSET=utf8 COMMENT='the relationship between routing and operations';

/*Table structure for table `routings` */

DROP TABLE IF EXISTS `routings`;

CREATE TABLE `routings` (
  `routing_id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `name` varchar(100) DEFAULT NULL,
  `description` varchar(255) DEFAULT NULL,
  `warehouse` int(11) DEFAULT NULL,
  `item_type` varchar(20) DEFAULT NULL COMMENT 'product or service',
  `cls_id` int(11) DEFAULT NULL COMMENT 'classification of service or product',
  `work_center_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.work_centers(work_center_id)',
  `default_flag` varchar(1) DEFAULT NULL COMMENT '''Y''means default routing',
  `cost_rollup_flag` varchar(1) DEFAULT NULL COMMENT 'not used',
  `comment` text,
  `status` varchar(20) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`routing_id`)
) ENGINE=InnoDB AUTO_INCREMENT=3219 DEFAULT CHARSET=utf8 COMMENT='a routing relating to service consists of several operations';

/*Table structure for table `sap_tpp_discount` */

DROP TABLE IF EXISTS `sap_tpp_discount`;

CREATE TABLE `sap_tpp_discount` (
  `id` smallint(20) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `sap_cost_center` varchar(12) DEFAULT NULL COMMENT '成本中心编码',
  `catalog_no` varchar(20) DEFAULT NULL COMMENT '物料号',
  `discount` float DEFAULT NULL COMMENT '折扣比率',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(20) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` varchar(20) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=1588 DEFAULT CHARSET=utf8 COMMENT='sap tpp价格折扣表';

/*Table structure for table `sequencing_clone_item_his` */

DROP TABLE IF EXISTS `sequencing_clone_item_his`;

CREATE TABLE `sequencing_clone_item_his` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `sequencing_internal_wo_id` int(11) DEFAULT NULL COMMENT '测序样品表外键',
  `clone_round_column_no` varchar(64) DEFAULT NULL COMMENT '克隆轮次柱号',
  `clone_round_no` varchar(64) DEFAULT NULL COMMENT '克隆轮次号',
  `status` varchar(64) DEFAULT NULL,
  `create_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=64 DEFAULT CHARSET=utf8 COMMENT='sequencing 克隆item每次排版生产历史信息表';

/*Table structure for table `sequencing_clone_round` */

DROP TABLE IF EXISTS `sequencing_clone_round`;

CREATE TABLE `sequencing_clone_round` (
  `clone_round_no` varchar(64) NOT NULL COMMENT '克隆轮次号',
  `process_instance_id` varchar(64) DEFAULT NULL COMMENT '流程实例id',
  `concentration` varchar(64) DEFAULT NULL COMMENT '整体浓度',
  `remark` text COMMENT '备注',
  `status` varchar(20) DEFAULT NULL,
  `create_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`clone_round_no`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='sequencing克隆轮次信息表';

/*Table structure for table `sequencing_internal_wo` */

DROP TABLE IF EXISTS `sequencing_internal_wo`;

CREATE TABLE `sequencing_internal_wo` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `order_no` varchar(64) DEFAULT NULL COMMENT '订单号',
  `item_no` varchar(64) DEFAULT NULL COMMENT 'item号',
  `sub_item_no` varchar(32) DEFAULT NULL COMMENT '基因拆分号',
  `mix_no` varchar(32) DEFAULT NULL COMMENT '数据来源gene_mix',
  `clone_no` varchar(64) DEFAULT NULL COMMENT '克隆号，唯一',
  `clone_round_no` varchar(64) DEFAULT NULL COMMENT '克隆轮次号',
  `clone_round_column_no` varchar(64) DEFAULT NULL COMMENT '克隆轮次柱号',
  `sequencing_oligo` varchar(64) DEFAULT NULL COMMENT '测序序引物',
  `resistance` varchar(64) DEFAULT NULL COMMENT '抗性',
  `size` int(11) DEFAULT NULL,
  `gene_remark1` text COMMENT 'Gene备注1',
  `gene_remark2` text COMMENT 'Gene备注2',
  `status` varchar(100) DEFAULT NULL,
  `remark` text COMMENT '备注',
  `mobile_last_remark` varchar(32) DEFAULT NULL COMMENT 'mobile最新备注',
  `create_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  `competence` varchar(32) DEFAULT NULL COMMENT '感受态',
  `confirm_date` datetime DEFAULT NULL COMMENT '测序表单确认时间',
  `sample_volume` varchar(64) DEFAULT NULL COMMENT '加样量',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=698 DEFAULT CHARSET=utf8;

/*Table structure for table `sequencing_reaction_item` */

DROP TABLE IF EXISTS `sequencing_reaction_item`;

CREATE TABLE `sequencing_reaction_item` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `sequencing_internal_wo_id` int(11) DEFAULT NULL COMMENT '测序样品表外键',
  `order_no` varchar(64) DEFAULT NULL COMMENT '订单号',
  `item_no` varchar(64) DEFAULT NULL COMMENT 'item号',
  `sub_item_no` varchar(32) DEFAULT NULL COMMENT '基因片段号',
  `mix_no` varchar(32) DEFAULT NULL COMMENT 'mix',
  `clone_no` varchar(64) DEFAULT NULL COMMENT '克隆号',
  `reaction_round_no` varchar(64) DEFAULT NULL COMMENT '反应轮次号',
  `reaction_round_column_no` varchar(64) DEFAULT NULL COMMENT '反应轮次柱号',
  `sequencing_oligo` varchar(64) DEFAULT NULL COMMENT '测序引物',
  `reaction_system` varchar(64) DEFAULT NULL COMMENT '体系',
  `sample_volume` varchar(64) DEFAULT NULL COMMENT '加样量',
  `T` varchar(64) DEFAULT NULL COMMENT 'T指标',
  `experiment_proposal` varchar(32) DEFAULT NULL COMMENT '备注',
  `remark` text COMMENT '备注',
  `mobile_last_remark` varchar(32) DEFAULT NULL COMMENT 'mobile最新备注',
  `status` varchar(100) DEFAULT NULL,
  `create_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  `special_scheme` varchar(64) DEFAULT NULL COMMENT '特殊方案',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=1268 DEFAULT CHARSET=utf8;

/*Table structure for table `sequencing_reaction_item_his` */

DROP TABLE IF EXISTS `sequencing_reaction_item_his`;

CREATE TABLE `sequencing_reaction_item_his` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `sequencing_internal_wo_id` int(11) DEFAULT NULL COMMENT '测序样品表外键',
  `reaction_id` int(11) DEFAULT NULL COMMENT '反应表外键',
  `reaction_round_column_no` varchar(64) DEFAULT NULL COMMENT '克隆轮次柱号',
  `reaction_round_no` varchar(64) DEFAULT NULL COMMENT '克隆轮次号',
  `status` varchar(64) DEFAULT NULL,
  `create_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=68 DEFAULT CHARSET=utf8 COMMENT='sequencing 反应item每次排版生产历史信息表';

/*Table structure for table `sequencing_reaction_round` */

DROP TABLE IF EXISTS `sequencing_reaction_round`;

CREATE TABLE `sequencing_reaction_round` (
  `reaction_round_no` varchar(64) NOT NULL COMMENT '反应板号',
  `process_instance_id` varchar(64) DEFAULT NULL COMMENT '流程实例id',
  `M13F47` varchar(64) DEFAULT NULL COMMENT 'M13F-77编号',
  `M13F77` varchar(64) DEFAULT NULL COMMENT 'M13F-47编号',
  `T7` varchar(64) DEFAULT NULL COMMENT 'T7编号',
  `M13R48` varchar(64) DEFAULT NULL COMMENT 'M13R-48编号',
  `M13R88` varchar(64) DEFAULT NULL COMMENT 'M13R-88编号',
  `T7TER` varchar(64) DEFAULT NULL COMMENT 'T7ter编号',
  `concentration` varchar(64) DEFAULT NULL COMMENT '整体浓度',
  `remark` text COMMENT '方案标注',
  `status` varchar(20) DEFAULT NULL,
  `create_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` varchar(64) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` varchar(64) NOT NULL,
  PRIMARY KEY (`reaction_round_no`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='sequencing反应轮次信息表';

/*Table structure for table `supply_confirm_log` */

DROP TABLE IF EXISTS `supply_confirm_log`;

CREATE TABLE `supply_confirm_log` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `order_no` int(11) DEFAULT NULL COMMENT 'reference order.order(order_no)',
  `content` longtext,
  `attachment` text COMMENT '附件路径',
  `status` varchar(20) DEFAULT NULL,
  `assign_date` datetime DEFAULT NULL,
  `assigner` int(11) DEFAULT NULL,
  `receive_date` datetime DEFAULT NULL,
  `receiver` int(11) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `subject` varchar(3000) DEFAULT NULL,
  `priority` int(11) DEFAULT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=139198 DEFAULT CHARSET=utf8 COMMENT='work order supply confirm的记录';

/*Table structure for table `vector_ark_info` */

DROP TABLE IF EXISTS `vector_ark_info`;

CREATE TABLE `vector_ark_info` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `vector_name` varchar(100) DEFAULT NULL COMMENT 'vector name',
  `order_no` varchar(20) DEFAULT NULL COMMENT 'concat order_no and item_no with "-"',
  `production_team` varchar(10) DEFAULT NULL COMMENT 'production team',
  `sequence` text COMMENT 'sequence',
  `resistance` varchar(50) DEFAULT NULL COMMENT 'resistance',
  `sequence_length` int(11) DEFAULT NULL COMMENT 'sequence length',
  `replicon` varchar(50) DEFAULT NULL COMMENT 'replicon',
  `copy_no` varchar(10) DEFAULT NULL COMMENT 'copy_no',
  `functional_element` varchar(80) DEFAULT NULL COMMENT 'functional element',
  `culture_condition` varchar(50) DEFAULT NULL COMMENT 'culture condition',
  `cloning_site` varchar(100) DEFAULT NULL COMMENT 'cloning site',
  `applied_order` varchar(20) DEFAULT NULL COMMENT 'applied order ',
  `comment` varchar(100) DEFAULT NULL COMMENT 'comment',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'creation_date',
  `created_by` int(11) NOT NULL COMMENT 'created_by',
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT 'modify_date',
  `modified_by` int(11) NOT NULL COMMENT 'modified_by',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=5168 DEFAULT CHARSET=utf8 COMMENT='gene vector ark information ,the data from excel through system';

/*Table structure for table `wo_batch_detail` */

DROP TABLE IF EXISTS `wo_batch_detail`;

CREATE TABLE `wo_batch_detail` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `wo_batch_id` int(11) DEFAULT NULL,
  `order_no` int(11) NOT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `fk_wo_batch_line` (`wo_batch_id`),
  KEY `fk_wo_batch_wo` (`order_no`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='not used';

/*Table structure for table `wo_batch_errors` */

DROP TABLE IF EXISTS `wo_batch_errors`;

CREATE TABLE `wo_batch_errors` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `wo_batch_id` int(11) DEFAULT NULL,
  `order_no` int(11) NOT NULL,
  `missing_qty` int(11) DEFAULT NULL,
  `missing_size` decimal(11,3) DEFAULT NULL,
  `reason` varchar(255) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `fk_wo_batch_error` (`wo_batch_id`),
  KEY `fk_wo_missing` (`order_no`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='not used';

/*Table structure for table `wo_batches` */

DROP TABLE IF EXISTS `wo_batches`;

CREATE TABLE `wo_batches` (
  `wo_batch_id` int(11) NOT NULL AUTO_INCREMENT,
  `batch_no` varchar(30) DEFAULT NULL,
  `batch_function` char(2) NOT NULL,
  `batch_type` varchar(100) DEFAULT NULL,
  `status` varchar(20) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `receive_date` datetime DEFAULT NULL,
  `received_by` int(11) DEFAULT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`wo_batch_id`),
  UNIQUE KEY `AK_un_batch_no` (`batch_no`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='not used';

/*Table structure for table `wo_group_assign_rules` */

DROP TABLE IF EXISTS `wo_group_assign_rules`;

CREATE TABLE `wo_group_assign_rules` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `attr_key` varchar(100) DEFAULT NULL COMMENT '唯一条件 用于检索',
  `work_group_id` int(11) DEFAULT NULL COMMENT '组别条件 这个条件可能会针对某个组有效',
  `values1` varchar(50) DEFAULT NULL COMMENT '条件值1 用户输入的值 maxSeq',
  `values2` varchar(50) DEFAULT NULL COMMENT '条件值2 用户输入的值 对应组别',
  `attr_type` varchar(11) DEFAULT NULL COMMENT '条件类型 可以根据条件类型查询该种类条件',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=133 DEFAULT CHARSET=utf8 COMMENT='the rules of oligo work orders assigned to work groups ';

/*Table structure for table `wo_operation_components` */

DROP TABLE IF EXISTS `wo_operation_components`;

CREATE TABLE `wo_operation_components` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `wo_operation_id` int(11) NOT NULL,
  `sequence_no` tinyint(4) NOT NULL,
  `storage_loc` varchar(200) DEFAULT NULL,
  `component_name` varchar(50) DEFAULT NULL,
  `uom` varchar(10) DEFAULT NULL,
  `description` varchar(250) DEFAULT NULL,
  `quantity_used` int(11) DEFAULT NULL,
  `per_item_quantity` int(11) DEFAULT NULL,
  `currency_code` varchar(10) DEFAULT NULL,
  `cost` decimal(11,3) DEFAULT NULL,
  `cost_basis` varchar(50) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) DEFAULT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `wo_operation_id` (`wo_operation_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='not used';

/*Table structure for table `wo_operation_resources` */

DROP TABLE IF EXISTS `wo_operation_resources`;

CREATE TABLE `wo_operation_resources` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `wo_operation_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.wo_operations(id)',
  `sequence_no` tinyint(4) DEFAULT NULL,
  `resource_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.resources(resource_id)',
  `location` varchar(100) DEFAULT NULL,
  `per_item_qty` int(11) DEFAULT NULL COMMENT '每个item用的量',
  `qty_issued` int(11) DEFAULT NULL COMMENT '需要多少量',
  `qty_used` int(11) DEFAULT NULL COMMENT '用了多少量',
  `status` varchar(20) DEFAULT NULL,
  `schedule_start_date` datetime DEFAULT NULL,
  `actual_start_date` datetime DEFAULT NULL,
  `schedule_complete_date` datetime DEFAULT NULL,
  `actual_complete_date` datetime DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) DEFAULT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `wo_operation_id` (`wo_operation_id`),
  KEY `resource_id` (`resource_id`)
) ENGINE=InnoDB AUTO_INCREMENT=266792 DEFAULT CHARSET=utf8 COMMENT='The relationship that is many to many between resources and operations of work orders';

/*Table structure for table `wo_operation_status_history` */

DROP TABLE IF EXISTS `wo_operation_status_history`;

CREATE TABLE `wo_operation_status_history` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `wo_operation_id` int(11) NOT NULL,
  `prior_stat` varchar(20) DEFAULT NULL,
  `current_stat` varchar(20) DEFAULT NULL,
  `next_wo_operation` int(11) DEFAULT NULL COMMENT 'failed operation后跳转的operation',
  `update_date` datetime NOT NULL,
  `updated_by` int(11) DEFAULT NULL,
  `update_reason` text,
  `note` text,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `wo_operation_id` (`wo_operation_id`)
) ENGINE=InnoDB AUTO_INCREMENT=7126 DEFAULT CHARSET=utf8;

/*Table structure for table `wo_operations` */

DROP TABLE IF EXISTS `wo_operations`;

CREATE TABLE `wo_operations` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `order_no` int(11) NOT NULL COMMENT 'reference manufacturing.work_orders(order_no)',
  `internal_quote_no` int(11) DEFAULT NULL COMMENT '保存内部Quote NO',
  `seq_no` int(11) DEFAULT NULL COMMENT 'sequnce number',
  `repeat_times` tinyint(4) DEFAULT '0',
  `traffic_lights` varchar(10) DEFAULT NULL,
  `timing_priority` char(1) DEFAULT NULL,
  `src_operation_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.operations(operation_id)',
  `setup_time` int(11) DEFAULT NULL,
  `exptd_start_date` datetime DEFAULT NULL COMMENT 'expect start time',
  `exptd_end_date` datetime DEFAULT NULL COMMENT 'expect end time',
  `actual_start_date` datetime DEFAULT NULL COMMENT 'actual start time',
  `actual_end_date` datetime DEFAULT NULL COMMENT 'actual end time',
  `custom_start_date` datetime DEFAULT NULL COMMENT 'manufacturing department start time',
  `custom_end_date` datetime DEFAULT NULL COMMENT 'manufacturing department end time',
  `processing_time` decimal(11,2) DEFAULT NULL COMMENT '当前operation到下一个不同的operation之间的时间段',
  `internal_order_no` int(11) DEFAULT NULL COMMENT 'referenc order.order(order_no)',
  `optional_flag` varchar(1) DEFAULT NULL COMMENT 'not used',
  `comments` text,
  `status` varchar(20) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  `timing_priority_changed` tinyint(4) DEFAULT '0' COMMENT '标示当前步骤因为什么原因不能由程序自动修改红绿灯  1：手工修改过步骤的红绿灯状态;2: 难度订单的步骤的红绿灯状态不能修改，且也不能手工修改',
  PRIMARY KEY (`id`),
  KEY `fk_wo_operation` (`order_no`),
  KEY `internal_order_no` (`internal_order_no`),
  KEY `src_operation_id` (`src_operation_id`)
) ENGINE=InnoDB AUTO_INCREMENT=53954270 DEFAULT CHARSET=utf8 COMMENT='The relationship that is many to many between operations andwork orders';

/*Table structure for table `wo_package_lines` */

DROP TABLE IF EXISTS `wo_package_lines`;

CREATE TABLE `wo_package_lines` (
  `line_id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `package_id` int(11) NOT NULL COMMENT 'reference shipping.wo_packages(package_id)',
  `wo_order_no` int(11) NOT NULL COMMENT 'reference manufacturing.work_orders(order_no)',
  `order_item_id` int(11) DEFAULT NULL COMMENT 'reference order.order_items(order_item_id)',
  `order_no` int(11) DEFAULT NULL COMMENT 'reference order.order_items(order_no)',
  `item_no` int(11) DEFAULT NULL COMMENT 'reference order.order_items(item_no)',
  `item_type` varchar(20) DEFAULT NULL COMMENT 'service/product',
  `catalog_no` varchar(20) DEFAULT NULL COMMENT 'reference order.order_items(catalog_no)',
  `vial_amt` int(11) DEFAULT NULL COMMENT 'reference manufacturing.work_order_lot(quantity)',
  `lot_no` varchar(2000) DEFAULT NULL COMMENT 'the same as manufacturing.work_order_lot(lot_no)',
  `inventory` int(11) DEFAULT NULL COMMENT 'not used',
  `location_code` varchar(20) DEFAULT NULL COMMENT 'not used',
  `quantity` int(11) DEFAULT NULL,
  `qty_uom` varchar(10) DEFAULT NULL,
  `size` decimal(11,3) DEFAULT NULL,
  `size_uom` varchar(30) DEFAULT NULL,
  `wo_created_date` datetime DEFAULT NULL,
  `status` varchar(20) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  `alt_order_no` varchar(20) DEFAULT NULL,
  PRIMARY KEY (`line_id`),
  KEY `package_id` (`package_id`),
  KEY `wo_order_no` (`wo_order_no`)
) ENGINE=InnoDB AUTO_INCREMENT=1103305 DEFAULT CHARSET=utf8 COMMENT='多个items被打包在一个wo package里';

/*Table structure for table `wo_packages` */

DROP TABLE IF EXISTS `wo_packages`;

CREATE TABLE `wo_packages` (
  `package_id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `package_no` varchar(20) DEFAULT NULL COMMENT 'auto incriment,No practical significance',
  `item_amount` int(11) DEFAULT NULL COMMENT '打包item的数量',
  `reserve_date` time DEFAULT NULL,
  `destination` varchar(100) DEFAULT NULL,
  `department` varchar(100) DEFAULT NULL COMMENT 'production work center',
  `dept_id` int(11) DEFAULT NULL COMMENT 'production work center id ,reference manufacturing.work_centers(work_center_id)',
  `comments` text,
  `status` varchar(10) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`package_id`)
) ENGINE=InnoDB AUTO_INCREMENT=33885 DEFAULT CHARSET=utf8 COMMENT='produduction department将work order打包发给NJ shipping department';

/*Table structure for table `wo_status_history` */

DROP TABLE IF EXISTS `wo_status_history`;

CREATE TABLE `wo_status_history` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `order_no` int(11) NOT NULL COMMENT 'reference manufacturing.work_orders(order_no)',
  `status_type` varchar(30) DEFAULT NULL COMMENT 'WORK_ORDER/WORK_ORDER_CANCEL/PRODUCT_QC/DOCUMENT_QC',
  `prior_stat` varchar(50) DEFAULT NULL,
  `status` varchar(50) NOT NULL,
  `update_date` datetime NOT NULL COMMENT 'process date',
  `updated_by` int(11) NOT NULL COMMENT 'processed by',
  `update_reason` varchar(250) DEFAULT NULL,
  `note` varchar(255) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `order_no` (`order_no`)
) ENGINE=InnoDB AUTO_INCREMENT=2694451 DEFAULT CHARSET=utf8 COMMENT='recording logs about status of work orders';

/*Table structure for table `work_center_assigned` */

DROP TABLE IF EXISTS `work_center_assigned`;

CREATE TABLE `work_center_assigned` (
  `id` smallint(6) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `warehouse_id` int(11) DEFAULT NULL,
  `item_type` varchar(20) DEFAULT NULL COMMENT 'service or product',
  `cls_id` tinyint(4) DEFAULT NULL COMMENT 'classification of product or serivce referenc product.product_classification(cls_id) or product.service_classification(cls_id)',
  `work_center_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.work_centers(work_center_id)',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `warehouse_id` (`warehouse_id`),
  KEY `work_center_id` (`work_center_id`)
) ENGINE=InnoDB AUTO_INCREMENT=968 DEFAULT CHARSET=utf8 COMMENT='Which work center is assigned to what types of service or product';

/*Table structure for table `work_centers` */

DROP TABLE IF EXISTS `work_centers`;

CREATE TABLE `work_centers` (
  `work_center_id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `name` varchar(100) DEFAULT NULL,
  `description` varchar(255) DEFAULT NULL,
  `supervisor` int(11) DEFAULT NULL,
  `default_flag` char(1) DEFAULT NULL COMMENT '''Y'' means default',
  `division` varchar(50) DEFAULT NULL,
  `BU` varchar(50) DEFAULT NULL COMMENT 'business unit',
  `warehouse_id` int(11) DEFAULT NULL,
  `dept_id` tinyint(4) DEFAULT NULL COMMENT 'reference system.department',
  `internal_cust_no` int(11) DEFAULT NULL COMMENT 'some manufacturing departments have one customer number,reference customer.customer(cust_no)',
  `comment` text,
  `soft_id` int(11) DEFAULT NULL COMMENT '用于记录排序顺序',
  `status` varchar(20) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) DEFAULT NULL,
  `WERKS` char(4) DEFAULT NULL COMMENT 'SAP 保存工厂',
  `commission_cost_center` char(6) DEFAULT NULL COMMENT 'SAP 成本中心',
  `center_type` varchar(100) DEFAULT NULL COMMENT '部门类型  oligo gene  antibody peptide',
  PRIMARY KEY (`work_center_id`)
) ENGINE=InnoDB AUTO_INCREMENT=37 DEFAULT CHARSET=utf8 COMMENT='manufacturing department';

/*Table structure for table `work_group_assigned_by_orderer` */

DROP TABLE IF EXISTS `work_group_assigned_by_orderer`;

CREATE TABLE `work_group_assigned_by_orderer` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `work_group_id` int(11) DEFAULT NULL,
  `order_created_by` int(11) DEFAULT NULL,
  `status` char(10) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=24 DEFAULT CHARSET=utf8 COMMENT='内部订单创建人对应生产小组关系表';

/*Table structure for table `work_group_resources` */

DROP TABLE IF EXISTS `work_group_resources`;

CREATE TABLE `work_group_resources` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `work_group_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.work_groups(work_group_id)',
  `resource_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.resources(resource_id)',
  `quantity` decimal(11,3) DEFAULT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `fk_resource` (`resource_id`),
  KEY `fk_workgroup_resource` (`work_group_id`)
) ENGINE=InnoDB AUTO_INCREMENT=505 DEFAULT CHARSET=utf8 COMMENT='The relationship between resource and work group';

/*Table structure for table `work_groups` */

DROP TABLE IF EXISTS `work_groups`;

CREATE TABLE `work_groups` (
  `work_group_id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `work_center_id` int(11) DEFAULT NULL COMMENT 'reference manufacturing.work_centers(work_center_id)',
  `name` varchar(100) DEFAULT NULL,
  `description` varchar(255) DEFAULT NULL,
  `group_function` varchar(30) DEFAULT NULL,
  `supervisor` int(11) DEFAULT NULL,
  `comment` text,
  `abr_code` varchar(3) DEFAULT NULL COMMENT 'abr_code and abr_no formed into tracking number,but now they are not used ',
  `abr_no` tinyint(4) DEFAULT NULL,
  `status` varchar(20) NOT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  `sap_work_center` varchar(100) DEFAULT NULL,
  `sap_cost_center` char(6) DEFAULT NULL COMMENT 'SAP成本中心',
  PRIMARY KEY (`work_group_id`),
  KEY `fk_work_center_group` (`work_center_id`)
) ENGINE=InnoDB AUTO_INCREMENT=184 DEFAULT CHARSET=utf8 COMMENT='A work center consists of several work groups,the function of the groups is different';

/*Table structure for table `work_order_group` */

DROP TABLE IF EXISTS `work_order_group`;

CREATE TABLE `work_order_group` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `work_group_id` int(11) NOT NULL COMMENT 'reference manufacturing.work_groups(work_group_id)',
  `work_percent` decimal(5,3) DEFAULT NULL COMMENT 'work group在此order中占的产值',
  `order_no` int(11) NOT NULL COMMENT 'work order',
  `work_group_spvs` int(11) DEFAULT NULL,
  `auto_flag` char(1) DEFAULT NULL COMMENT '标志工单是否是手动分配还是自动分配',
  `received_flag` char(1) DEFAULT NULL COMMENT '标志这个组别下的工单有没有被接收',
  `created_by` int(11) NOT NULL,
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `work_group_id` (`work_group_id`),
  KEY `order_no` (`order_no`)
) ENGINE=InnoDB AUTO_INCREMENT=1306710 DEFAULT CHARSET=utf8 COMMENT='one work order can be manufactured by one or more than one work group';

/*Table structure for table `work_order_lot` */

DROP TABLE IF EXISTS `work_order_lot`;

CREATE TABLE `work_order_lot` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `work_order_no` int(11) NOT NULL COMMENT 'reference manufacturing.work_orders(order_no)',
  `dept_code` varchar(100) DEFAULT NULL COMMENT 'Departments shorthand',
  `work_group_code` varchar(100) DEFAULT NULL COMMENT 'work group shorthand',
  `storage_temperature` int(11) DEFAULT NULL,
  `ship_temperature` int(11) DEFAULT NULL,
  `lot_no` varchar(100) DEFAULT NULL COMMENT '生产批号',
  `lot_no_type` tinyint(4) DEFAULT NULL,
  `quantity` varchar(20) DEFAULT NULL,
  `lot_desc` varchar(500) DEFAULT NULL,
  `adtl_info1` varchar(100) DEFAULT NULL COMMENT 'additonal information(Peptide的性状属性，就是 白色粉末、黄色粉末、黄色固体。这些是生成coa文件的附加信息)',
  `comments` text,
  `status` varchar(20) DEFAULT NULL,
  `manufacturing_date` datetime DEFAULT NULL COMMENT '该批次的生产日期',
  `location` char(1) DEFAULT NULL COMMENT '该批次发往地 0 all,1 cn,2 us',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `work_order_no` (`work_order_no`)
) ENGINE=InnoDB AUTO_INCREMENT=159839 DEFAULT CHARSET=utf8 COMMENT='work orders的生产批号';

/*Table structure for table `work_orders` */

DROP TABLE IF EXISTS `work_orders`;

CREATE TABLE `work_orders` (
  `order_no` int(11) NOT NULL AUTO_INCREMENT COMMENT 'primary key',
  `alt_order_no` varchar(20) DEFAULT NULL,
  `type` varchar(30) DEFAULT NULL COMMENT '目前无意义',
  `item_type` varchar(20) NOT NULL COMMENT 'product or service',
  `cls_id` tinyint(4) NOT NULL COMMENT 'reference product.product_classification or product.service_classification',
  `order_date` datetime DEFAULT NULL COMMENT 'sales order 的order_date',
  `expr_date` datetime DEFAULT NULL COMMENT 'sales orders 的expr_date',
  `reopen_flag` tinyint(2) DEFAULT '0' COMMENT '标志wo对应的sales order是否被reopen,1指reopen过',
  `source` varchar(30) DEFAULT NULL COMMENT 'Sales Order or Internal Order',
  `status` varchar(20) DEFAULT NULL,
  `interface_ship_flag` tinyint(4) DEFAULT '0' COMMENT '标志是否在erp发货,1标识发货',
  `document_qc` varchar(20) DEFAULT NULL,
  `document_qc_date` datetime DEFAULT NULL,
  `product_qc` varchar(20) DEFAULT NULL,
  `product_qc_date` datetime DEFAULT NULL,
  `document_qa` varchar(20) DEFAULT NULL,
  `document_qa_date` datetime DEFAULT NULL,
  `product_qa` varchar(20) DEFAULT NULL,
  `product_qa_date` datetime DEFAULT NULL,
  `experiment_data_type` varchar(255) DEFAULT NULL,
  `host_name` varchar(100) DEFAULT NULL,
  `host_amount` int(11) DEFAULT NULL,
  `host_no` varchar(500) DEFAULT NULL,
  `so_no` int(11) NOT NULL COMMENT 'reference order.order(order_no) or order.mfg_order(order_no)',
  `so_item_no` int(11) DEFAULT NULL COMMENT 'reference order.order_items(item_no) or order.mfg_order_items(item_no)',
  `order_item_id` int(11) DEFAULT NULL COMMENT 'reference order.order_items(order_item_id)',
  `wo_reference` text COMMENT '保存父节点，兄弟节点生成的work_orders 的order_no  以逗号分隔的',
  `seq_no` int(11) DEFAULT NULL,
  `work_center` tinyint(4) NOT NULL COMMENT 'reference manufacturing.work_centers(work_center_id)',
  `work_center_spvs` smallint(6) DEFAULT NULL,
  `qa_group` int(11) DEFAULT NULL,
  `qa_clerk` int(11) DEFAULT NULL,
  `qc_group` int(11) DEFAULT NULL,
  `qc_clerk` int(11) DEFAULT NULL,
  `priority` varchar(30) DEFAULT NULL,
  `warehouse_id` tinyint(4) NOT NULL,
  `description` varchar(255) DEFAULT NULL,
  `catalog_no` varchar(20) NOT NULL,
  `item_name` varchar(200) DEFAULT NULL,
  `quantity` int(11) DEFAULT '0',
  `qty_completed` int(11) DEFAULT '0',
  `qty_uom` varchar(10) DEFAULT NULL,
  `size` decimal(11,3) DEFAULT '0.000',
  `size_completed` decimal(11,3) DEFAULT '0.000',
  `size_uom` varchar(30) DEFAULT NULL,
  `standard_routine` int(11) DEFAULT NULL COMMENT 'reference manufacturing.routings(routing_id)',
  `storage_location` varchar(100) DEFAULT NULL COMMENT '对应order_items 中的 storage_location',
  `timing_priority` char(1) DEFAULT NULL COMMENT 'peptide 服务 红绿灯 ',
  `critical_priority` char(1) DEFAULT NULL COMMENT '标志部门订单的优先等级',
  `schedule_start` datetime DEFAULT NULL COMMENT '系统计算的计划时间',
  `schedule_end` datetime DEFAULT NULL,
  `schedule_change_flag` tinyint(4) DEFAULT NULL COMMENT '标志是否改过schedule date，1标志改过',
  `actual_start` datetime DEFAULT NULL,
  `actual_end` datetime DEFAULT NULL,
  `custom_start` datetime DEFAULT NULL COMMENT 'customer要求的计划时间',
  `custom_end` datetime DEFAULT NULL,
  `comment` varchar(500) DEFAULT NULL,
  `tam_comments` varchar(5000) DEFAULT NULL COMMENT '生产部门填写的信息给TAM看的',
  `ref_wo_no` int(11) DEFAULT NULL COMMENT '工单失效后会重新生成新的工单，这个字段就保存着工单之间的这种关系',
  `us_shippable` tinyint(4) DEFAULT '1' COMMENT 'reference order.order_items(shippable)',
  `shipping_dest` varchar(50) DEFAULT NULL COMMENT 'shipping destination(department)',
  `vendor_type` varchar(30) DEFAULT NULL COMMENT 'For wo generated from stock order, we mush use product supplier to determin the pack flow. If CN OEM, then pack, if US OEM, then no pack.',
  `adtl_info1` varchar(100) DEFAULT NULL,
  `adtl_info2` varchar(100) DEFAULT NULL,
  `passed_one_time` tinyint(4) DEFAULT '1' COMMENT '工单失败的次数',
  `vc_email_sent` tinyint(4) DEFAULT '0' COMMENT '标志当前工单有没有发送supply email   0和null  没发送     1：已发送',
  `receive_antigen` int(11) DEFAULT NULL COMMENT '标志是否已接收抗原肽，1标识已接收(该字段作用扩展到oligo被gene部门的接收)',
  `client_receive_time` datetime DEFAULT NULL COMMENT '存储WO需求部门接收时间, antibody接收antigen, gene接收oligo',
  `company_id` tinyint(4) NOT NULL DEFAULT '1',
  `crpt_reason` text COMMENT '让步放行原因',
  `crpt_status` varchar(20) DEFAULT NULL COMMENT '让步放行状态',
  `crpt_person` varchar(20) DEFAULT NULL COMMENT '让步放行责任人',
  `creation_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_by` int(11) NOT NULL,
  `modify_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `modified_by` int(11) NOT NULL,
  `processInstanceId` varchar(64) DEFAULT NULL COMMENT '表示当前的item已经被mes触发了，生成了工作流程',
  `sap_order_no` varchar(20) DEFAULT NULL,
  `order_number` varchar(10) DEFAULT NULL COMMENT '保存传给SAP的订单号',
  `process_instance_id` varchar(64) DEFAULT NULL COMMENT '表示当前的item已经被mes触发了，生成了工作流程',
  `werks` char(4) DEFAULT NULL COMMENT '生产工厂 1100 1200 1700 ',
  PRIMARY KEY (`order_no`),
  KEY `so_no` (`so_no`,`so_item_no`),
  KEY `order_item_id` (`order_item_id`),
  KEY `alt_order_no` (`alt_order_no`),
  KEY `catalog_no` (`catalog_no`),
  KEY `order_number` (`order_number`,`so_item_no`),
  KEY `idx_sap_order_no` (`sap_order_no`)
) ENGINE=InnoDB AUTO_INCREMENT=8365550 DEFAULT CHARSET=utf8 COMMENT='The company internal production orders,one work order is  one-to-one correspondence to  one item of one sales order ';

/*!40101 SET SQL_MODE=@OLD_SQL_MODE */;
/*!40014 SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS */;
/*!40014 SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS */;
/*!40111 SET SQL_NOTES=@OLD_SQL_NOTES */;

