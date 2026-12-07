<template>
  <el-dialog
    v-model="show"
    width="1100px"
    :title="!!form?.id ? 'EDIT PURCHASE ORDER' : 'CREATE NEW PURCHASE ORDER'"
    :close-on-click-modal="false"
    top="5vh"
  >
    <el-form label-width="160px" label-position="left">
      <!-- Purchase Order Header -->
      <el-card shadow="never" class="mb-4">
        <template #header>
          <span class="font-semibold">PURCHASE ORDER INFORMATION</span>
        </template>

        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item
              label="Sales Order Number"
              :error="errors.salesOrderId"
            >
              <el-select
                v-model="form.salesOrderId"
                placeholder="Select sales order"
                filterable
                default-first-option
                @change="(v) => loadFormfromSalesOrder(v)"
                clearable
              >
                <el-option
                  v-for="salesOrder in salesOrders"
                  :key="salesOrder.id"
                  :value="salesOrder.id"
                  :label="salesOrder.number"
                >
                  <div class="flex gap-2 justify-between">
                    <div>{{ salesOrder.number }}</div>
                    <div class="text-gray-500">
                      {{ salesOrder.referenceNumber }}
                    </div>
                  </div>
                </el-option>
              </el-select>
            </el-form-item>

            <el-form-item label="Purchase Order Date">
              <el-date-picker
                v-model="form.date"
                type="date"
                placeholder="Date of purchase order"
                format="DD-MMM-YYYY"
                value-format="YYYY-MM-DD"
                style="width: 100%"
              />
            </el-form-item>

            <el-form-item label="Order Type" :error="errors.orderType">
              <el-select
                v-model="form.orderType"
                placeholder="Select order type"
                default-first-option
              >
                <el-option
                  v-for="type in orderTypes"
                  :key="type"
                  :value="type"
                  :label="type"
                />
              </el-select>
            </el-form-item>

            <el-form-item
              label="Reference Number"
              :error="errors.referenceNumber"
            >
              <el-input
                placeholder="Reference number"
                v-model="form.referenceNumber"
              />
            </el-form-item>
          </el-col>

          <el-col :span="12">
            <el-form-item label="Title" :error="errors.title">
              <el-input
                placeholder="Purchase order title"
                v-model="form.title"
              />
            </el-form-item>

            <el-form-item label="Description" :error="errors.description">
              <el-input
                type="textarea"
                :rows="4"
                placeholder="Purchase order description"
                v-model="form.description"
              />
            </el-form-item>
          </el-col>
        </el-row>
      </el-card>

      <!-- Supplier Information -->
      <el-card shadow="never" class="mb-4">
        <template #header>
          <span class="font-semibold">SUPPLIER INFORMATION</span>
        </template>

        <el-form-item label="Supplier" :error="errors.supplierId">
          <el-select
            v-model="form.supplierId"
            placeholder="Select supplier"
            filterable
            default-first-option
            @change="(v) => handleChangeSupplier(v)"
          >
            <el-option
              v-for="supplier in suppliers"
              :key="supplier.id"
              :value="supplier.id"
              :label="supplier.name"
            />
            <template #prefix>
              <el-icon><ElIconOfficeBuilding /></el-icon>
            </template>
          </el-select>
        </el-form-item>

        <el-form-item label="Supplier Address" :error="errors.supplierAddress">
          <el-input
            type="textarea"
            :rows="3"
            placeholder="Supplier address"
            v-model="form.supplierAddress"
          />
        </el-form-item>
      </el-card>

      <!-- Payment Terms -->
      <el-card shadow="never" class="mb-4">
        <template #header>
          <span class="font-semibold">PAYMENT TERMS</span>
        </template>

        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="Currency" :error="errors.currency">
              <el-radio-group v-model="form.currency" fill="rgb(149, 212, 117)">
                <el-radio-button
                  v-for="curr in currencies"
                  :key="curr"
                  :value="curr"
                  :label="curr"
                />
              </el-radio-group>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="Currency Rate" :error="errors.currencyRate">
              <el-input type="number" v-model="form.currencyRate" :min="0" />
            </el-form-item>
          </el-col>
        </el-row>

        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="Payment Method" :error="errors.paymentMethod">
              <el-radio-group
                v-model="form.paymentMethod"
                fill="rgb(149, 212, 117)"
              >
                <el-radio-button
                  v-for="method in paymentMethods"
                  :key="method.value"
                  :value="method.value"
                >
                  {{ method.label }}
                </el-radio-button>
              </el-radio-group>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="Term of Payment" :error="errors.termOfPayment">
              <el-select
                v-model="form.termOfPayment"
                placeholder="Select payment term"
                default-first-option
              >
                <el-option
                  v-for="term in termOfPayments"
                  :key="term.value"
                  :value="term.value"
                  :label="term.label"
                />
              </el-select>
            </el-form-item>
          </el-col>
        </el-row>

        <el-form-item label="Apply VAT">
          <el-switch
            v-model="form.applyVat"
            @change="calculateTotals"
            style="
              --el-switch-on-color: rgb(149, 212, 117);
              --el-switch-off-color: #ff4949;
            "
            inline-prompt
            active-text="Yes"
            inactive-text="No"
          />
        </el-form-item>
      </el-card>

      <!-- Delivery Terms -->
      <el-card shadow="never" class="mb-4">
        <template #header>
          <span class="font-semibold">DELIVERY TERMS</span>
        </template>

        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item
              label="Delivery Method"
              :error="errors.deliveryMethod"
            >
              <el-select
                v-model="form.deliveryMethod"
                placeholder="Select delivery method"
                default-first-option
              >
                <el-option
                  v-for="method in deliveryMethods"
                  :key="method.value"
                  :value="method.value"
                  :label="method.label"
                />
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item
              label="Term of Delivery"
              :error="errors.termOfDelivery"
            >
              <el-select
                v-model="form.termOfDelivery"
                placeholder="Select delivery term"
                default-first-option
              >
                <el-option
                  v-for="term in termOfDeliveries"
                  :key="term.value"
                  :value="term.value"
                  :label="term.label"
                />
              </el-select>
            </el-form-item>
          </el-col>
        </el-row>

        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="Delivery Date" :error="errors.deliveryDate">
              <el-date-picker
                v-model="form.deliveryDate"
                type="date"
                placeholder="Expected delivery date"
                format="DD-MMM-YYYY"
                value-format="YYYY-MM-DD"
                style="width: 100%"
              />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="Destination" :error="errors.destination">
              <el-input placeholder="Destination" v-model="form.destination" />
            </el-form-item>
          </el-col>
        </el-row>

        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item label="Warehouse" :error="errors.warehouse">
              <el-input placeholder="Warehouse" v-model="form.warehouse" />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item
              label="Packing Condition"
              :error="errors.packingCondition"
            >
              <el-input
                placeholder="Packing condition"
                v-model="form.packingCondition"
              />
            </el-form-item>
          </el-col>
        </el-row>

        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item
              label="Shipping Address"
              :error="errors.shippingAddress"
            >
              <el-input
                type="textarea"
                :rows="4"
                placeholder="Shipping address"
                v-model="form.shippingAddress"
              />
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="Partial Shipment">
              <el-switch
                v-model="form.partialShipment"
                style="
                  --el-switch-on-color: rgb(149, 212, 117);
                  --el-switch-off-color: #ff4949;
                "
                inline-prompt
                active-text="Yes"
                inactive-text="No"
              />
            </el-form-item>
          </el-col>
        </el-row>
      </el-card>

      <!-- Terms & Conditions -->
      <el-card shadow="never" class="mb-4">
        <template #header>
          <span class="font-semibold">TERMS & CONDITIONS</span>
        </template>

        <el-form-item
          label="Terms & Conditions"
          :error="errors.termsAndConditions"
        >
          <el-input
            type="textarea"
            :rows="2"
            placeholder="Terms and conditions"
            v-model="form.termsAndConditions"
          />
        </el-form-item>

        <el-form-item label="Notes" :error="errors.notes">
          <el-input
            type="textarea"
            :rows="2"
            placeholder="Additional notes"
            v-model="form.notes"
          />
        </el-form-item>
      </el-card>

      <!-- Purchase Order Items -->
      <el-card shadow="never" body-style="padding: 0">
        <template #header>
          <div class="flex items-center justify-between">
            <span class="font-semibold">
              PURCHASE ORDER ITEMS ({{ form.items.length }})
            </span>
            <div>
              <el-button
                type="success"
                link
                :icon="ElIconUpload"
                :loading="isImporting"
                @click="triggerImportItems"
              >
                {{ isImporting ? "Importing..." : "Import Items" }}
              </el-button>
              <el-button
                v-if="form.items.length > 0"
                :icon="ElIconDelete"
                link
                type="danger"
                @click="
                  () => {
                    form.items = [];
                    currentPage = 1;
                    calculateTotals();
                  }
                "
              >
                Delete All Items
              </el-button>
              <input
                ref="importInputRef"
                type="file"
                accept=".xlsx,.xls"
                class="hidden"
                @change="handleImportItems"
              />
            </div>
          </div>
        </template>

        <ItemErrorsAlert :errors="errors.items" />

        <el-table
          :data="pagedItems"
          stripe
          v-loading="isImporting"
          border
          :row-class-name="
            ({ rowIndex }) =>
              Array.isArray(errors.items) &&
              errors.items.some((e) => Number(e.property) === rowIndex)
                ? 'bg-red-100!'
                : ''
          "
        >
          <el-table-column
            label="#"
            width="60"
            :index="(i) => (currentPage - 1) * pageSize + i + 1"
            type="index"
          />

          <el-table-column label="Part Number" min-width="160">
            <template #default="{ row }">
              <el-select
                v-model="row.partNumber"
                placeholder="Select Part Number"
                @change="(v) => setMaterial(v, row)"
                filterable
                default-first-option
              >
                <el-option
                  v-for="material in materials"
                  :key="material.partNumber"
                  :value="material.partNumber"
                  :label="material.partNumber"
                >
                  <span style="float: left" class="font-mono mr-2">
                    {{ material.partNumber }}
                  </span>
                  <span
                    style="
                      float: right;
                      color: var(--el-text-color-secondary);
                      font-size: 13px;
                    "
                  >
                    {{ material.name }}
                  </span>
                </el-option>
              </el-select>
            </template>
          </el-table-column>

          <el-table-column label="Description" min-width="200">
            <template #default="{ row }">
              <el-input
                v-model="row.description"
                type="textarea"
                :rows="1"
                placeholder="Item description"
              />
            </template>
          </el-table-column>

          <el-table-column label="Quantity" width="120" align="center">
            <template #default="{ row }">
              <el-input-number
                controls-position="right"
                v-model="row.quantity"
                style="width: 100%"
                @change="calculateTotals"
                class="font-mono"
                :parser="(v) => Number(v.replace(/\./g, '').replace(',', '.'))"
                :formatter="
                  (value) => {
                    if (!value) return '';
                    const parts = value.toString().split('.');
                    parts[0] = parts[0].replace(/\B(?=(\d{3})+(?!\d))/g, '.');
                    return parts.join(',');
                  }
                "
              />
            </template>
          </el-table-column>

          <el-table-column label="Unit Price" width="160">
            <template #default="{ row }">
              <el-input
                v-model="row.unitPrice"
                class="font-mono w-full"
                @change="calculateTotals"
                :parser="(v) => Number(v.replace(/\./g, '').replace(',', '.'))"
                @keydown.tab="(e) => handleTab(e, row)"
                :formatter="
                  (value) => {
                    if (!value) return '';
                    const parts = value.toString().split('.');
                    parts[0] = parts[0].replace(/\B(?=(\d{3})+(?!\d))/g, '.');
                    return parts.join(',');
                  }
                "
              />
            </template>
          </el-table-column>

          <el-table-column label="Amount" width="150" align="right">
            <template #default="{ row }">
              <span class="w-full font-mono">
                {{
                  toDecimal(
                    row.quantity * row.unitPrice,
                    form.currency,
                    form.currency === "IDR" ? 0 : 2,
                  )
                }}
              </span>
            </template>
          </el-table-column>

          <el-table-column width="80" align="center">
            <template #header>
              <el-button
                type="success"
                :icon="ElIconPlus"
                @click="addItem"
                link
              />
            </template>
            <template #default="{ row }">
              <el-button
                tabindex="-1"
                type="danger"
                :icon="ElIconDelete"
                @click="removeItem(row)"
                link
              ></el-button>
            </template>
          </el-table-column>
        </el-table>

        <div
          v-if="form.items.length > pageSize"
          class="flex justify-end p-3 border-t border-[#ebeef5]"
        >
          <el-pagination
            v-model:current-page="currentPage"
            :page-size="pageSize"
            :total="form.items.length"
            layout="prev, pager, next, total"
            background
            size="small"
          />
        </div>
      </el-card>

      <!-- Purchase Order Summary -->
      <el-card shadow="never" class="mt-4">
        <el-row :gutter="20">
          <el-col :span="12" :offset="12">
            <div class="space-y-2">
              <div class="flex justify-between text-base">
                <span>Subtotal:</span>
                <div
                  class="font-mono font-semibold w-50! text-right border border-[#dcdfe6] rounded-sm px-2 py-1"
                >
                  {{
                    toDecimal(
                      totals.subtotal,
                      form.currency,
                      form.currency === "IDR" ? 0 : 2,
                    )
                  }}
                </div>
              </div>
              <div class="flex justify-between text-base">
                <span>Discount:</span>
                <el-input
                  v-model="form.discount"
                  @change="calculateTotals"
                  class="font-mono font-bold w-50!"
                  :parser="
                    (v) => Number(v.replace(/\./g, '').replace(',', '.'))
                  "
                  :formatter="
                    (value) => {
                      if (!value) return '';
                      const parts = value.toString().split('.');
                      parts[0] = parts[0].replace(/\B(?=(\d{3})+(?!\d))/g, '.');
                      return parts.join(',');
                    }
                  "
                />
              </div>
              <div class="flex justify-between text-base" v-if="form.applyVat">
                <span class="flex-1">VAT (11%):</span>
                <div
                  class="font-mono font-semibold w-50! text-right border border-[#dcdfe6] rounded-sm px-2 py-1"
                >
                  {{
                    toDecimal(
                      totals.vat,
                      form.currency,
                      form.currency === "IDR" ? 0 : 2,
                    )
                  }}
                </div>
              </div>
              <div
                class="flex justify-between text-lg font-semibold text-green-600"
              >
                <span>Grand Total:</span>
                <div
                  class="font-mono w-50! text-right border border-[#dcdfe6] rounded-sm px-2 py-1"
                >
                  {{
                    toDecimal(
                      totals.grandTotal,
                      form.currency,
                      form.currency === "IDR" ? 0 : 2,
                    )
                  }}
                </div>
              </div>
            </div>
          </el-col>
        </el-row>
      </el-card>
    </el-form>

    <template #footer>
      <el-button
        :icon="ElIconCircleCloseFilled"
        @click="closeForm"
        type="info"
        plain
      >
        CANCEL
      </el-button>
      <el-button
        :icon="ElIconSuccessFilled"
        type="success"
        @click="save"
        :loading="isSaving"
      >
        SAVE PURCHASE ORDER
      </el-button>
    </template>
  </el-dialog>
</template>

<script setup>
import {
  currencies,
  termOfPayments,
  termOfDeliveries,
  paymentMethods,
  deliveryMethods,
} from "~/constants";
import dayjs from "dayjs";
import { gql } from "@apollo/client";
import ExcelJS from "exceljs";

const emit = defineEmits(["saved"]);
const { companyId } = storeToRefs(useSharedStore());
const request = useRequest();

const orderTypes = ["Stock Order", "Delivery", "Emergency Order"];

const defaultValue = {
  status: "Draft",
  discount: 0,
  items: [],
  date: dayjs().format("YYYY-MM-DDTHH:mm:ss.SSSZ"),
  currency: "IDR",
  currencyRate: 1,
  orderType: "Stock Order",
  termOfPayment: "30 Days",
  termOfDelivery: "FOB",
  paymentMethod: "Bank Transfer",
  deliveryMethod: "",
  partialShipment: false,
  applyVat: true,
  referenceNumber: "",
  supplierAddress: "",
};

// Local state
const show = ref(false);

const form = ref({ ...defaultValue });
const errors = ref({});
const isSaving = ref(false);

const suppliers = ref([]);
const users = ref([]);
const materials = ref([]);
const salesOrders = ref([]);

useGraphqlQuery(
  gql`
    query ($status: [SalesOrderStatus!], $unProcessed: Boolean) {
      suppliers {
        id
        name
        address
      }
      users {
        id
        name
      }
      materials {
        partNumber
        name
        model
        description
        purchasePrice
      }
      salesOrders(status: $status, unProcessed: $unProcessed) {
        id
        number
        date
        title
        referenceNumber
        description
        currency
        notes
        termOfPayment
        termsAndConditions
        termOfDelivery
        paymentMethod
        requestType
        SalesOrderItems {
          sortOrder
          partNumber
          description
          quantity
          unitPrice
        }
      }
    }
  `,
  {
    variables: {
      status: ["Confirmed", "Sent"],
      unProcessed: true,
    },
  },
)
  .then((result) => {
    suppliers.value = result.data.suppliers;
    users.value = result.data.users;
    materials.value = result.data.materials;
    salesOrders.value = result.data.salesOrders;
  })
  .catch((error) => {
    console.error("Failed to fetch GraphQL data:", error);
  });

function setMaterial(partNumber, item) {
  const material = materials.value.find((m) => m.partNumber === partNumber);
  if (material) {
    item.description = [material.name, material.model]
      .filter(Boolean)
      .join(" - ");
    item.unitPrice = material.purchasePrice;
    calculateTotals();
  }
}

// Expose method to open form from parent
const openForm = (data = {}) => {
  form.value = {
    ...data,
    date: data.date || dayjs().format("YYYY-MM-DDTHH:mm:ss.SSSZ"),
    status: data.status || "Draft",
    discount: data.discount || 0,
    currency: data.currency || "IDR",
    currencyRate: data.currencyRate || 1,
    orderType: data.orderType || "Stock Order",
    termOfPayment: data.termOfPayment || "30 Days",
    termOfDelivery: data.termOfDelivery || "FOB",
    paymentMethod: data.paymentMethod || "Bank Transfer",
    deliveryMethod: data.deliveryMethod || "",
    partialShipment: data.partialShipment || false,
    applyVat: data.applyVat ?? true,
    referenceNumber: data.referenceNumber || "",
    supplierAddress: data.supplierAddress || "",
    items: data.items
      ? JSON.parse(JSON.stringify(data.items))
      : [
          {
            partNumber: "",
            description: "",
            quantity: 1,
            unitPrice: 0,
          },
        ],
  };

  errors.value = {};
  show.value = true;
  currentPage.value = 1;
  calculateTotals();
};

const closeForm = () => {
  show.value = false;
  form.value = { ...defaultValue };
  errors.value = {};
  currentPage.value = 1;
};

const save = async () => {
  try {
    isSaving.value = true;
    errors.value = {};

    const url = form.value.id
      ? `/api/purchase-orders/${form.value.id}`
      : "/api/purchase-orders";

    const res = await request(url, {
      method: form.value.id ? "PATCH" : "POST",
      body: { ...form.value, companyId: companyId.value },
    });

    ElMessage.success("Purchase order saved successfully");
    emit("saved", res);
    closeForm();
  } catch (error) {
    errors.value = parseError(error);
  } finally {
    isSaving.value = false;
  }
};

const totals = reactive({
  subtotal: 0,
  vat: 0,
  grandTotal: 0,
});

const pageSize = 15;
const currentPage = ref(1);

const pagedItems = computed(() => {
  const start = (currentPage.value - 1) * pageSize;
  return form.value.items.slice(start, start + pageSize);
});

function lastPage() {
  return Math.max(1, Math.ceil(form.value.items.length / pageSize));
}

function addItem() {
  if (!form.value.items) {
    form.value.items = [];
  }
  form.value.items.push({
    partNumber: "",
    description: "",
    quantity: 1,
    unitPrice: 0,
  });
  currentPage.value = lastPage();
  calculateTotals();
}

function removeItem(row) {
  const index = form.value.items.indexOf(row);
  if (index === -1) return;
  form.value.items.splice(index, 1);
  if (currentPage.value > lastPage()) {
    currentPage.value = lastPage();
  }
  calculateTotals();
}

function calculateTotals() {
  if (!form.value.items || form.value.items.length === 0) {
    totals.subtotal = 0;
    totals.vat = 0;
    totals.grandTotal = 0;
    return;
  }

  totals.subtotal = form.value.items.reduce(
    (acc, item) => acc + item.quantity * item.unitPrice,
    0,
  );

  totals.vat = form.value.applyVat ? totals.subtotal * 0.11 : 0;
  totals.grandTotal = totals.subtotal + totals.vat - (form.value.discount || 0);
}

function handleTab(e, row) {
  const index = form.value.items.indexOf(row);
  if (index === form.value.items.length - 1) {
    addItem();
  }
}

// IMPORT ITEMS FROM EXCEL
const importInputRef = ref(null);
const isImporting = ref(false);

function triggerImportItems() {
  importInputRef.value?.click();
}

async function handleImportItems(e) {
  const file = e.target.files?.[0];
  if (!file) return;

  try {
    isImporting.value = true;

    const buffer = await file.arrayBuffer();
    const workbook = new ExcelJS.Workbook();
    await workbook.xlsx.load(buffer);
    const worksheet = workbook.worksheets[0];

    const notFound = [];
    const imported = [];

    worksheet.eachRow((row, rowNumber) => {
      // Skip header row
      if (rowNumber === 1) return;

      const partNumber = row.getCell(1).value?.toString().trim();
      const quantity = Number(row.getCell(2).value) || 0;

      if (!partNumber) return;

      const material = materials.value.find((m) => m.partNumber === partNumber);

      if (!material) {
        notFound.push(partNumber);
        return;
      }

      imported.push({
        partNumber: material.partNumber,
        description: [material.name, material.model]
          .filter(Boolean)
          .join(" - "),
        quantity: quantity || 1,
        unitPrice: material.purchasePrice,
      });
    });

    if (imported.length) {
      // Remove empty placeholder row before adding imported items
      form.value.items = form.value.items.filter((item) => item.partNumber);
      form.value.items.push(...imported);
      currentPage.value = 1;
      calculateTotals();
    }

    if (notFound.length) {
      ElMessage.warning(
        `Part number(s) not found and skipped: ${notFound.join(", ")}`,
      );
    }

    if (imported.length) {
      ElMessage.success(`${imported.length} item(s) imported successfully`);
    }
  } catch (error) {
    ElMessage.error(error.message || "Failed to import items");
  } finally {
    isImporting.value = false;
    e.target.value = "";
  }
}

function handleChangeSupplier(supplierId) {
  const supplier = suppliers.value.find((s) => s.id === supplierId);
  form.value.supplierAddress = supplier?.address || "";
}

function loadFormfromSalesOrder(salesOrderId) {
  const salesOrder = salesOrders.value.find((s) => s.id === salesOrderId);
  if (!salesOrder) return;

  const { id, SalesOrderItems, ...rest } = salesOrder;
  const items = [];
  items.push(
    ...SalesOrderItems.map((i) => ({
      partNumber: i.partNumber,
      description: i.name || i.description,
      quantity: i.quantity,
      unitPrice:
        materials.value.find((m) => m.partNumber === i.partNumber)
          ?.purchasePrice ?? 0,
    })),
  );

  form.value = {
    ...rest,
    salesOrderId: id,
    applyVat: form.value.applyVat ?? true,
    items,
  };
  calculateTotals();
}

defineExpose({ openForm });
</script>
