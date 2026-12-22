# 
======================== .github/workflows/build-apk.yml ========================
name: Build Android APK
on:
  workflow_dispatch:
  push:
    branches: [ main ]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'
      - name: Build debug APK
        run: gradle :app:assembleDebug
      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: Ayman-Telecom-POS-debug
          path: app/build/outputs/apk/debug/app-debug.apk


======================== README_AR.md ========================
# أيمن الاتصالات POS — نسخة أولية

هذه حزمة **مصدر Android** وليست ملف APK جاهزاً. تم إعداد سير عمل GitHub Actions لبناء APK دون الحاجة إلى كمبيوتر محلي.

## الموجود في النسخة الأولية
- واجهة عربية RTL بألوان أزرق وأبيض.
- تسجيل دخول تجريبي: `admin / 1234` و `cashier / 1234`.
- لوحة تحكم أولية.
- إضافة المنتجات وسعر البيع والكمية وIMEI اختياري.
- تسجيل بيع سريع وخصم وحدة من المخزون.
- حفظ المنتجات والمبيعات محلياً على الهاتف.

## بناء APK باستخدام الهاتف فقط
1. أنشئ مستودعاً جديداً على GitHub من متصفح الهاتف.
2. ارفع جميع ملفات هذا المشروع مع الحفاظ على المجلدات.
3. افتح تبويب **Actions** في المستودع.
4. شغّل **Build Android APK** (أو انتظر البناء بعد رفع الملفات).
5. بعد نجاح البناء، افتح نتيجة التشغيل ونزّل artifact باسم `Ayman-Telecom-POS-debug`.
6. فك ضغط الملف لتحصل على `app-debug.apk` ثم ثبّته على الهاتفين.

## مهم قبل الاستخدام التجاري
هذه نسخة تجريبية أولية وليست نظاماً جاهزاً للتشغيل التجاري. بيانات الدخول تجريبية وغير آمنة ويجب استبدالها قبل الاستخدام. التخزين حالياً محلي على كل هاتف؛ **المزامنة بين الهاتفين، إدارة آمنة للمستخدمين، IMEI متعدد الأجهزة، الفواتير الحرارية وPDF، النسخ الاحتياطي، الضرائب والتقارير المحاسبية غير منفذة بعد**. يلزم بناء خادم مزامنة موثوق واختبار تعارضات البيانات قبل تشغيل الهاتفين على مخزون واحد.


======================== app/build.gradle.kts ========================
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("org.jetbrains.kotlin.plugin.compose")
}
android {
    namespace = "com.aymantelecom.pos"
    compileSdk = 35
    defaultConfig {
        applicationId = "com.aymantelecom.pos"
        minSdk = 26
        targetSdk = 35
        versionCode = 1
        versionName = "0.1.0"
    }
    buildFeatures { compose = true }
}
dependencies {
    implementation(platform("androidx.compose:compose-bom:2024.12.01"))
    implementation("androidx.activity:activity-compose:1.10.0")
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.material:material-icons-extended")
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.8.7")
    implementation("com.google.code.gson:gson:2.11.0")
    debugImplementation("androidx.compose.ui:ui-tooling")
}


======================== app/src/main/AndroidManifest.xml ========================
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application
        android:allowBackup="true"
        android:label="أيمن الاتصالات POS"
        android:supportsRtl="true"
        android:theme="@android:style/Theme.Material.Light.NoActionBar">
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>


======================== app/src/main/java/com/aymantelecom/pos/MainActivity.kt ========================
package com.aymantelecom.pos

import android.content.Context
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.text.input.PasswordVisualTransformation
import androidx.compose.ui.unit.dp
import com.google.gson.Gson
import com.google.gson.reflect.TypeToken

private val Blue = androidx.compose.ui.graphics.Color(0xFF1769AA)
private val PaleBlue = androidx.compose.ui.graphics.Color(0xFFEAF3FB)

data class Product(val name: String, val price: Double, val qty: Int, val imei: String = "")

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { AymanApp() }
    }
}

@Composable
fun AymanApp() {
    val context = LocalContext.current
    val prefs = remember { context.getSharedPreferences("ayman_pos", Context.MODE_PRIVATE) }
    var loggedIn by remember { mutableStateOf(false) }
    var userRole by remember { mutableStateOf("المدير") }
    var page by remember { mutableStateOf("الرئيسية") }
    var products by remember { mutableStateOf(loadProducts(prefs)) }
    var sales by remember { mutableIntStateOf(prefs.getInt("sales_count", 0)) }
    var total by remember { mutableStateOf(prefs.getString("sales_total", "0.00") ?: "0.00") }

    MaterialTheme(
        colorScheme = lightColorScheme(primary = Blue, secondary = Blue, background = androidx.compose.ui.graphics.Color(0xFFF5F8FC))
    ) {
        if (!loggedIn) {
            LoginScreen { role ->
                userRole = role
                loggedIn = true
            }
        } else {
            Scaffold(
                topBar = {
                    TopAppBar(
                        title = { Text("أيمن الاتصالات", fontWeight = FontWeight.Bold) },
                        actions = { Text(userRole, modifier = Modifier.padding(end = 16.dp), color = Blue) }
                    )
                },
                bottomBar = {
                    NavigationBar {
                        listOf("الرئيسية", "المنتجات", "المبيعات", "الإعدادات").forEach { item ->
                            NavigationBarItem(
                                selected = page == item,
                                onClick = { page = item },
                                icon = {
                                    Icon(
                                        when (item) {
                                            "الرئيسية" -> Icons.Default.Home
                                            "المنتجات" -> Icons.Default.Inventory2
                                            "المبيعات" -> Icons.Default.PointOfSale
                                            else -> Icons.Default.Settings
                                        }, contentDescription = item
                                    )
                                },
                                label = { Text(item) }
                            )
                        }
                    }
                }
            ) { padding ->
                when (page) {
                    "الرئيسية" -> Dashboard(
                        padding, products.size, sales, total,
                        onProducts = { page = "المنتجات" }, onSales = { page = "المبيعات" }
                    )
                    "المنتجات" -> ProductsScreen(
                        padding, products,
                        onAdd = { name, price, qty, imei ->
                            products = products + Product(name, price, qty, imei)
                            saveProducts(prefs, products)
                        },
                        onDelete = { p ->
                            products = products - p
                            saveProducts(prefs, products)
                        }
                    )
                    "المبيعات" -> SalesScreen(padding, products) { product ->
                        if (product.qty > 0) {
                            val idx = products.indexOf(product)
                            products = products.toMutableList().also {
                                it[idx] = product.copy(qty = product.qty - 1)
                            }
                            saveProducts(prefs, products)
                            sales += 1
                            val newTotal = (total.toDoubleOrNull() ?: 0.0) + product.price
                            total = "%.2f".format(java.util.Locale.US, newTotal)
                            prefs.edit().putInt("sales_count", sales).putString("sales_total", total).apply()
                        }
                    }
                    else -> SettingsScreen(padding, userRole)
                }
            }
        }
    }
}

@Composable
fun LoginScreen(onLogin: (String) -> Unit) {
    var username by remember { mutableStateOf("") }
    var password by remember { mutableStateOf("") }
    var error by remember { mutableStateOf(false) }
    Box(Modifier.fillMaxSize().padding(24.dp), contentAlignment = Alignment.Center) {
        Card(shape = RoundedCornerShape(24.dp), colors = CardDefaults.cardColors(containerColor = androidx.compose.ui.graphics.Color.White)) {
            Column(Modifier.fillMaxWidth().padding(24.dp), horizontalAlignment = Alignment.CenterHorizontally, verticalArrangement = Arrangement.spacedBy(14.dp)) {
                Icon(Icons.Default.PhoneAndroid, null, tint = Blue, modifier = Modifier.size(52.dp))
                Text("أيمن الاتصالات", style = MaterialTheme.typography.headlineSmall, color = Blue, fontWeight = FontWeight.Bold)
                Text("نظام نقاط البيع", color = MaterialTheme.colorScheme.onSurfaceVariant)
                OutlinedTextField(username, { username = it }, label = { Text("اسم المستخدم") }, singleLine = true)
                OutlinedTextField(password, { password = it }, label = { Text("كلمة المرور") }, singleLine = true, visualTransformation = PasswordVisualTransformation())
                if (error) Text("بيانات الدخول غير صحيحة", color = MaterialTheme.colorScheme.error)
                Button(onClick = {
                    // Demo credentials; replace with secure account management before real deployment.
                    if (username == "admin" && password == "1234") onLogin("المدير")
                    else if (username == "cashier" && password == "1234") onLogin("الكاشير")
                    else error = true
                }, modifier = Modifier.fillMaxWidth().height(50.dp)) { Text("تسجيل الدخول") }
                Text("تجريبي: admin / 1234 أو cashier / 1234", style = MaterialTheme.typography.bodySmall, color = MaterialTheme.colorScheme.onSurfaceVariant)
            }
        }
    }
}

@Composable
fun Dashboard(padding: PaddingValues, productCount: Int, sales: Int, total: String, onProducts: () -> Unit, onSales: () -> Unit) {
    Column(Modifier.fillMaxSize().padding(padding).padding(16.dp), verticalArrangement = Arrangement.spacedBy(14.dp)) {
        Text("لوحة التحكم", style = MaterialTheme.typography.headlineSmall, fontWeight = FontWeight.Bold)
        Text("مرحباً بك في نظام إدارة المحل")
        Row(horizontalArrangement = Arrangement.spacedBy(10.dp)) {
            StatCard("عدد المنتجات", productCount.toString(), Modifier.weight(1f))
            StatCard("عدد الفواتير", sales.toString(), Modifier.weight(1f))
        }
        StatCard("إجمالي المبيعات", "$total د.أ", Modifier.fillMaxWidth())
        Button(onClick = onSales, modifier = Modifier.fillMaxWidth().height(52.dp)) {
            Icon(Icons.Default.PointOfSale, null); Spacer(Modifier.width(8.dp)); Text("بدء عملية بيع")
        }
        OutlinedButton(onClick = onProducts, modifier = Modifier.fillMaxWidth().height(52.dp)) {
            Icon(Icons.Default.Inventory2, null); Spacer(Modifier.width(8.dp)); Text("إدارة المنتجات")
        }
        Card(colors = CardDefaults.cardColors(containerColor = PaleBlue)) {
            Text("البيانات محفوظة على هذا الهاتف حالياً. ربط الهاتفين والمزامنة يحتاجان إعداد خادم مشترك في مرحلة لاحقة.", Modifier.padding(16.dp))
        }
    }
}

@Composable
fun StatCard(title: String, value: String, modifier: Modifier = Modifier) {
    Card(modifier, shape = RoundedCornerShape(18.dp), colors = CardDefaults.cardColors(containerColor = androidx.compose.ui.graphics.Color.White)) {
        Column(Modifier.padding(18.dp), verticalArrangement = Arrangement.spacedBy(6.dp)) {
            Text(title, color = MaterialTheme.colorScheme.onSurfaceVariant)
            Text(value, style = MaterialTheme.typography.headlineMedium, color = Blue, fontWeight = FontWeight.Bold)
        }
    }
}

@Composable
fun ProductsScreen(padding: PaddingValues, products: List<Product>, onAdd: (String, Double, Int, String) -> Unit, onDelete: (Product) -> Unit) {
    var name by remember { mutableStateOf("") }
    var price by remember { mutableStateOf("") }
    var qty by remember { mutableStateOf("1") }
    var imei by remember { mutableStateOf("") }
    var showForm by remember { mutableStateOf(false) }
    Column(Modifier.fillMaxSize().padding(padding).padding(16.dp)) {
        Row(verticalAlignment = Alignment.CenterVertically) {
            Text("المنتجات والمخزون", style = MaterialTheme.typography.titleLarge, fontWeight = FontWeight.Bold, modifier = Modifier.weight(1f))
            Button(onClick = { showForm = !showForm }) { Text("إضافة منتج") }
        }
        if (showForm) {
            Card(Modifier.fillMaxWidth().padding(vertical = 10.dp)) {
                Column(Modifier.padding(12.dp), verticalArrangement = Arrangement.spacedBy(8.dp)) {
                    OutlinedTextField(name, { name = it }, label = { Text("اسم المنتج") }, modifier = Modifier.fillMaxWidth())
                    OutlinedTextField(price, { price = it }, label = { Text("سعر البيع (د.أ)") }, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal), modifier = Modifier.fillMaxWidth())
                    OutlinedTextField(qty, { qty = it }, label = { Text("الكمية") }, keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number), modifier = Modifier.fillMaxWidth())
                    OutlinedTextField(imei, { imei = it }, label = { Text("IMEI (اختياري)") }, modifier = Modifier.fillMaxWidth())
                    Button(onClick = {
                        val p = price.toDoubleOrNull()
                        val q = qty.toIntOrNull()
                        if (name.isNotBlank() && p != null && p >= 0 && q != null && q >= 0) {
                            onAdd(name.trim(), p, q, imei.trim())
                            name = ""; price = ""; qty = "1"; imei = ""; showForm = false
                        }
                    }, modifier = Modifier.fillMaxWidth()) { Text("حفظ المنتج") }
                }
            }
        }
        if (products.isEmpty()) {
            Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) { Text("لا توجد منتجات بعد. أضف أول منتج.") }
        } else {
            LazyColumn(verticalArrangement = Arrangement.spacedBy(8.dp), contentPadding = PaddingValues(vertical = 10.dp)) {
                items(products) { p ->
                    Card {
                        Row(Modifier.fillMaxWidth().padding(12.dp), verticalAlignment = Alignment.CenterVertically) {
                            Column(Modifier.weight(1f)) {
                                Text(p.name, fontWeight = FontWeight.Bold)
                                Text("${p.price} د.أ  •  الكمية: ${p.qty}")
                                if (p.imei.isNotBlank()) Text("IMEI: ${p.imei}", style = MaterialTheme.typography.bodySmall)
                            }
                            IconButton(onClick = { onDelete(p) }) { Icon(Icons.Default.Delete, "حذف") }
                        }
                    }
                }
            }
        }
    }
}

@Composable
fun SalesScreen(padding: PaddingValues, products: List<Product>, onSell: (Product) -> Unit) {
    Column(Modifier.fillMaxSize().padding(padding).padding(16.dp)) {
        Text("المبيعات", style = MaterialTheme.typography.titleLarge, fontWeight = FontWeight.Bold)
        Text("اختر المنتج لتسجيل عملية بيع سريعة.", modifier = Modifier.padding(vertical = 8.dp))
        if (products.isEmpty()) Text("أضف منتجات أولاً من قسم المنتجات.")
        LazyColumn(verticalArrangement = Arrangement.spacedBy(8.dp)) {
            items(products) { p ->
                Card {
                    Row(Modifier.fillMaxWidth().padding(12.dp), verticalAlignment = Alignment.CenterVertically) {
                        Column(Modifier.weight(1f)) {
                            Text(p.name, fontWeight = FontWeight.Bold)
                            Text("${p.price} د.أ • المتوفر ${p.qty}")
                        }
                        Button(onClick = { onSell(p) }, enabled = p.qty > 0) { Text("بيع") }
                    }
                }
            }
        }
    }
}

@Composable
fun SettingsScreen(padding: PaddingValues, role: String) {
    Column(Modifier.fillMaxSize().padding(padding).padding(16.dp), verticalArrangement = Arrangement.spacedBy(12.dp)) {
        Text("الإعدادات", style = MaterialTheme.typography.titleLarge, fontWeight = FontWeight.Bold)
        ListItem(headlineContent = { Text("اسم المحل") }, supportingContent = { Text("أيمن الاتصالات") }, leadingContent = { Icon(Icons.Default.Store, null) })
        ListItem(headlineContent = { Text("العملة") }, supportingContent = { Text("الدينار الأردني (د.أ)") }, leadingContent = { Icon(Icons.Default.Payments, null) })
        ListItem(headlineContent = { Text("المستخدم الحالي") }, supportingContent = { Text(role) }, leadingContent = { Icon(Icons.Default.Person, null) })
        Text("نسخة أولية تجريبية: الطباعة، PDF، الحسابات المتقدمة، ومزامنة الهاتفين ليست مفعّلة بعد.", color = MaterialTheme.colorScheme.error)
    }
}

private fun loadProducts(prefs: android.content.SharedPreferences): List<Product> {
    return try {
        val raw = prefs.getString("products", "[]") ?: "[]"
        val type = object : TypeToken<List<Product>>() {}.type
        Gson().fromJson<List<Product>>(raw, type) ?: emptyList()
    } catch (_: Exception) { emptyList() }
}
private fun saveProducts(prefs: android.content.SharedPreferences, products: List<Product>) {
    prefs.edit().putString("products", Gson().toJson(products)).apply()
}


======================== build.gradle.kts ========================
plugins {
    id("com.android.application") version "8.7.3" apply false
    id("org.jetbrains.kotlin.android") version "2.0.21" apply false
    id("org.jetbrains.kotlin.plugin.compose") version "2.0.21" apply false
}


======================== gradle.properties ========================
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official


======================== settings.gradle.kts ========================
pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories { google(); mavenCentral() }
}
rootProject.name = "AymanTelecomPOS"
include(":app")

