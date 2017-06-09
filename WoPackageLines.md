package com.genscript.gsscm.manufacture.entity;

import java.io.Serializable;
import java.math.BigDecimal;
import java.util.Date;
import java.util.List;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.Table;
import javax.persistence.Transient;

import org.apache.commons.lang.builder.ToStringBuilder;

import com.genscript.core.orm.hibernate.BaseEntity;
import com.genscript.gsscm.pborder.entity.OrderItem;
import com.genscript.gsscm.pborder.entity.OrderMain;


@Entity
@Table(name = "wo_package_lines", catalog = "manufacturing")
public class WoPackageLines extends BaseEntity implements Serializable {
	/**
	 * 
	 */
	private static final long serialVersionUID = 7920453028382886312L;
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Integer lineId;
	private Integer packageId;
	private Integer woOrderNo;
	private Integer orderItemId;
	private Integer orderNo;
	private Integer itemNo;
	private String itemType;
	private String catalogNo;
	private Integer vialAmt;
	private String lotNo;
	private Integer inventory;
	private String locationCode;
	private Integer quantity;
	private String qtyUom;
	private BigDecimal size;
	private String sizeUom;
	private String status;
	@Transient
	private WorkOrder workOrder;
	@Transient
	private List<WorkOrderLot> woLotList;

	private Date woCreatedDate;
	@Transient
	private String shipvia;

	@Transient
	private String packageNo;
	@Transient
	private OrderItem oi;
	@Transient
	private OrderMain o;

	@Transient
	private String createdByStr;

	public Integer getLineId() {
		return lineId;
	}
	public void setLineId(Integer lineId) {
		this.lineId = lineId;
	}
	public Integer getPackageId() {
		return packageId;
	}
	public void setPackageId(Integer packageId) {
		this.packageId = packageId;
	}
	public Integer getWoOrderNo() {
		return woOrderNo;
	}
	public void setWoOrderNo(Integer woOrderNo) {
		this.woOrderNo = woOrderNo;
	}
	public Integer getOrderItemId() {
		return orderItemId;
	}
	public void setOrderItemId(Integer orderItemId) {
		this.orderItemId = orderItemId;
	}
	public Integer getOrderNo() {
		return orderNo;
	}
	public void setOrderNo(Integer orderNo) {
		this.orderNo = orderNo;
	}
	public Integer getItemNo() {
		return itemNo;
	}
	public void setItemNo(Integer itemNo) {
		this.itemNo = itemNo;
	}
	public String getItemType() {
		return itemType;
	}
	public void setItemType(String itemType) {
		this.itemType = itemType;
	}
	public String getCatalogNo() {
		return catalogNo;
	}
	public void setCatalogNo(String catalogNo) {
		this.catalogNo = catalogNo;
	}
	public String getLotNo() {
		return lotNo;
	}
	public void setLotNo(String lotNo) {
		this.lotNo = lotNo;
	}
	public Integer getInventory() {
		return inventory;
	}
	public void setInventory(Integer inventory) {
		this.inventory = inventory;
	}
	public String getLocationCode() {
		return locationCode;
	}
	public void setLocationCode(String locationCode) {
		this.locationCode = locationCode;
	}
	public Integer getQuantity() {
		return quantity;
	}
	public void setQuantity(Integer quantity) {
		this.quantity = quantity;
	}
	public String getQtyUom() {
		return qtyUom;
	}
	public void setQtyUom(String qtyUom) {
		this.qtyUom = qtyUom;
	}
	public BigDecimal getSize() {
		return size;
	}
	public void setSize(BigDecimal size) {
		this.size = size;
	}
	public String getSizeUom() {
		return sizeUom;
	}
	public void setSizeUom(String sizeUom) {
		this.sizeUom = sizeUom;
	}
	public String getStatus() {
		return status;
	}
	public void setStatus(String status) {
		this.status = status;
	}
	public WorkOrder getWorkOrder() {
		return workOrder;
	}
	public void setWorkOrder(WorkOrder workOrder) {
		this.workOrder = workOrder;
	}
	@Override
	public String toString() {
		return ToStringBuilder.reflectionToString(this);
	}

	public Integer getVialAmt() {
		return vialAmt;
	}
	public void setVialAmt(Integer vialAmt) {
		this.vialAmt = vialAmt;
	}
	public Date getWoCreatedDate() {
		return woCreatedDate;
	}
	public void setWoCreatedDate(Date woCreatedDate) {
		this.woCreatedDate = woCreatedDate;
	}
	public String getShipvia() {
		return shipvia;
	}
	public void setShipvia(String shipvia) {
		this.shipvia = shipvia;
	}

	public OrderItem getOi() {
		return oi;
	}
	public void setOi(OrderItem oi) {
		this.oi = oi;
	}
	public OrderMain getO() {
		return o;
	}
	public void setO(OrderMain o) {
		this.o = o;
	}
	public String getPackageNo() {
		return packageNo;
	}
	public void setPackageNo(String packageNo) {
		this.packageNo = packageNo;
	}

	public String getCreatedByStr() {
		return createdByStr;
	}
	public void setCreatedByStr(String createdByStr) {
		this.createdByStr = createdByStr;
	}
	public List<WorkOrderLot> getWoLotList() {
		return woLotList;
	}
	public void setWoLotList(List<WorkOrderLot> woLotList) {
		this.woLotList = woLotList;
	}

	
}
