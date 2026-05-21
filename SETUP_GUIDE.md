# 🚀 Guía de Instalación y Ejecución

## ✅ Prerrequisitos

Asegúrate de tener instalado:
- Node.js v18+ o superior
- npm o yarn
- Expo CLI: `npm install -g expo-cli`
- Git para version control

---

## 📦 Instalación

### 1. Instalar dependencias
```bash
cd Desafio_3-Finance-app
npm install
# o
yarn install
```

### 2. Verificar que todo esté listo
```bash
expo --version
npm list react-native
```

---

## 🔥 Ejecutar la Aplicación

### Opción 1: En tu dispositivo (Recomendado)

#### Para Android:
```bash
expo start --android
```

#### Para iOS (solo en Mac):
```bash
expo start --ios
```

#### Para Web:
```bash
expo start --web
```

### Opción 2: Con Expo Go
```bash
expo start
```
Luego, escanea el código QR con la app "Expo Go" en tu dispositivo:
- iOS: App Store > Expo Go
- Android: Google Play > Expo Go

### Opción 3: Emulador local
```bash
# Android Emulator debe estar abierto
expo start --android

# o iOS Simulator
expo start --ios
```

---

## 🧪 Pruebas de Funcionalidad

### 1. Prueba Persona 1 (Auth)
- [ ] Abre la app
- [ ] Click "Crear Cuenta"
- [ ] Completa: email válido, contraseña 6+ caracteres
- [ ] Verifica el registro
- [ ] Inicia sesión
- [ ] Verifica que llega al Dashboard
- [ ] Click en logout
- [ ] Verifica que regresa a Login
- [ ] Intenta login con credenciales incorrectas
- [ ] Verifica mensajes de error

### 2. Prueba Persona 2 (Transacciones)
- [ ] Ve a tab "Transacciones"
- [ ] Click "+ Agregar"
- [ ] Ingresa: $100, Tipo: Ingreso, Categoría: Otros
- [ ] Guarda y verifica que aparece en la lista
- [ ] Crea gasto: $30, Tipo: Gasto, Categoría: Alimentación
- [ ] Aplica filtro por categoría "Alimentación"
- [ ] Edita una transacción
- [ ] Elimina una transacción (confirma el diálogo)
- [ ] Verifica que se actualicen los balances

### 3. Prueba Persona 3 (Cuentas)
- [ ] Ve a tab "Cuentas"
- [ ] Click "+ Agregar Cuenta"
- [ ] Crea: "Mi Billetera" tipo "Efectivo" balance $500
- [ ] Crea: "Mi Tarjeta" tipo "Tarjeta" balance $0
- [ ] Verifica que aparezcan en la lista
- [ ] Edita una cuenta (cambiar nombre)
- [ ] Intenta eliminar una cuenta (debe funcionar)
- [ ] Crea transacción desde una cuenta
- [ ] Verifica que el balance se actualice automáticamente
- [ ] Intenta eliminar cuenta con transacciones (debe fallar)

### 4. Prueba Persona 4 (Presupuestos)
- [ ] Ve a tab "Presupuestos"
- [ ] Click "+ Agregar Presupuesto"
- [ ] Crea: "Alimentación" límite $300
- [ ] Crea: "Entretenimiento" límite $200
- [ ] Verifica que aparezcan en la lista
- [ ] Crea transacción de gasto en Alimentación por $250
- [ ] Verifica que el presupuesto muestre 83% (alerta naranja)
- [ ] Crea otro gasto en Alimentación por $100
- [ ] Verifica que el presupuesto muestre 117% (excedido en rojo)
- [ ] Edita un presupuesto (cambiar límite)
- [ ] Elimina un presupuesto

### 5. Prueba Persona 5 (Dashboard)
- [ ] Ve a tab "Inicio"
- [ ] Verifica que se muestre el balance total de cuentas
- [ ] Verifica que aparezcan las cuentas principales
- [ ] Verifica el resumen mensual (ingresos, gastos, balance)
- [ ] Verifica que haya una gráfica de gastos por categoría
- [ ] Click "Ver detalles" debe ir a Transacciones
- [ ] Verifica botones rápidos (Nueva Transacción, Nueva Cuenta, etc.)
- [ ] Refresh/Recargar la pantalla
- [ ] Verifica que los datos se actualicen

---

## 🐛 Solución de Problemas

### La app no inicia
```bash
# Limpiar cache
expo start --clear

# o
rm -rf node_modules package-lock.json
npm install
```

### Error: "Módulo no encontrado"
```bash
npm install
# Verifica que todas las dependencias estén listadas en package.json
```

### Firebase Auth no funciona
```
Verifica en firebaseConfig.js que:
- apiKey es válida
- projectId es correcto
- authDomain es correcto
- Storage bucket es correcto
```

### Firestore rechaza escrituras
```
En Firebase Console:
1. Ve a Firestore Database
2. Ve a Rules (Reglas)
3. Agrega reglas permisivas para desarrollo:

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

### La app se congela o es lenta
- Verifica la conexión a internet
- Cierra otras apps que usen recursos
- Reinicia Expo: `expo start --clear`

---

## 📱 Dispositivos Compatibles

- ✅ Android 5.0+
- ✅ iOS 12.0+
- ✅ Web Browsers (Chrome, Firefox, Safari)

---

## 🔐 Configuración de Seguridad

Para producción, actualiza las Firestore Rules:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Proteger colección de usuarios
    match /users/{userId} {
      allow read, write: if request.auth.uid == userId;
    }
    
    // Proteger cuentas
    match /accounts/{accountId} {
      allow read, write: if request.auth != null && 
        resource.data.userId == request.auth.uid;
    }
    
    // Proteger transacciones
    match /transactions/{transactionId} {
      allow read, write: if request.auth != null &&
        resource.data.userId == request.auth.uid;
    }
    
    // Proteger presupuestos
    match /budgets/{budgetId} {
      allow read, write: if request.auth != null &&
        resource.data.userId == request.auth.uid;
    }
    
    // Categorías son públicas pero read-only
    match /categories/{categoryId} {
      allow read: if request.auth != null;
      allow write: if false;
    }
  }
}
```

---

## 📊 Estructura de Datos

### Firestore Structure:
```
finance-app-6fbb6/
├── users/
│   └── {uid}
│       ├── email: string
│       ├── name: string
│       └── createdAt: timestamp
├── accounts/
│   └── {accountId}
│       ├── userId: string
│       ├── name: string
│       ├── type: string
│       ├── balance: number
│       └── createdAt: timestamp
├── transactions/
│   └── {transactionId}
│       ├── userId: string
│       ├── accountId: string
│       ├── type: "income" | "expense"
│       ├── amount: number
│       ├── category: string
│       ├── description: string
│       ├── date: string (YYYY-MM-DD)
│       └── createdAt: timestamp
├── budgets/
│   └── {budgetId}
│       ├── userId: string
│       ├── category: string
│       ├── limit: number
│       ├── spent: number
│       ├── month: number
│       ├── year: number
│       └── createdAt: timestamp
└── categories/
    └── {categoryId}
        ├── name: string
        ├── color: string
        ├── isDefault: boolean
        └── createdAt: timestamp
```

---

## 🎨 Temas de Color (UI)

- **Primario:** `#2196F3` (Azul)
- **Éxito:** `#4CAF50` (Verde)
- **Error:** `#FF6B6B` (Rojo)
- **Alerta:** `#FF9800` (Naranja)
- **Fondo:** `#f5f5f5` (Gris claro)
- **Texto:** `#333` (Oscuro)
- **Secundario:** `#999` (Gris oscuro)

---

## 📞 Contacto & Soporte

Si tienes problemas:
1. Revisa el README.md
2. Consulta IMPLEMENTATION_SUMMARY.md
3. Verifica COMMIT_GUIDE.md
4. Abre un issue en GitHub

---

## 🎯 Checklist Final Antes de Entregar

- [ ] App inicia sin errores
- [ ] Login/Register funciona
- [ ] Puedes crear cuentas
- [ ] Puedes registrar transacciones
- [ ] Puedes crear presupuestos
- [ ] Dashboard muestra estadísticas
- [ ] Filtros funcionan
- [ ] Gráficas se muestran correctamente
- [ ] Alerts se muestran en presupuestos
- [ ] Logout funciona
- [ ] Persistencia de sesión (app cierra y abre, mantiene login)
- [ ] Todos los commits están hechos

---

¡Listo para entregar! 🚀
