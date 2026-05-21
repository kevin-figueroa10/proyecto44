# FinanceApp - Aplicación de Gestión Financiera Personal

## 📊 Descripción General
Aplicación móvil en React Native que permite a los usuarios llevar un registro completo de sus finanzas personales con múltiples cuentas, transacciones, presupuestos por categoría y estadísticas visuales.

---

## 👥 Distribución por Personas

### **PERSONA 1: Autenticación & Configuración (10%)**
**Responsable:** Autenticación, navegación base y configuración del proyecto

#### Archivos asignados:
- `src/context/AuthContext.js` - Contexto de autenticación con persistencia
- `src/screens/LoginScreen.js` - Pantalla de login con validaciones
- `src/screens/RegisterScreen.js` - Pantalla de registro de usuario
- `src/services/firebaseConfig.js` - Configuración de Firebase/Auth
- `src/navigation/RootNavigation.js` - Navegación raíz (Auth vs App)
- `src/navigation/AuthStack.js` - Stack de pantallas de autenticación
- `App.js` - Punto de entrada con AuthProvider

#### Funcionalidades implementadas:
✅ Login con email y contraseña  
✅ Registro de nuevo usuario  
✅ Validación de campos (email, contraseña min 6 caracteres)  
✅ Mensajes de error específicos por tipo de falla  
✅ Persistencia de sesión con AsyncStorage  
✅ Cierre de sesión  
✅ Navegación condicional (Auth Stack vs App Tabs)

#### Commits sugeridos:
```
1. feat(auth): Configurar Firebase y AuthContext
2. feat(auth): Implementar Login y Register screens
3. feat(auth): Añadir validaciones y mensajes de error
4. feat(auth): Configurar persistencia de sesión
```

---

### **PERSONA 2: Gestión de Transacciones - CRUD (45%)**
**Responsable:** Sistema completo de transacciones con filtros

#### Archivos asignados:
- `src/screens/TransactionsScreen.js` - Lista de transacciones con filtros
- `src/screens/TransactionFormScreen.js` - Formulario para agregar/editar transacciones
- `src/services/transactionService.js` - Funciones CRUD de transacciones
- `src/navigation/AppTabs.js` - Tab Navigation con Transacciones

#### Funcionalidades implementadas:
✅ Lista de transacciones con FlatList  
✅ Formulario para crear nueva transacción  
✅ Formulario para editar transacción existente  
✅ Eliminar transacción con diálogo de confirmación  
✅ Filtro por categoría  
✅ Filtro por cuenta  
✅ Filtro por tipo (ingreso/gasto)  
✅ Transacciones asociadas a cuentas específicas  
✅ Actualización automática de saldo al CRUD

#### Commits sugeridos:
```
1. feat(transactions): Crear TransactionsScreen con FlatList
2. feat(transactions): Implementar TransactionFormScreen (create/edit)
3. feat(transactions): Agregar filtros por categoría y cuenta
4. feat(transactions): Implementar delete con confirmación
```

---

### **PERSONA 3: Cuentas Múltiples & Gestión de Saldos (15%)**
**Responsable:** CRUD de cuentas y cálculo de saldos dinámicos

#### Archivos a crear:
- `src/screens/AccountsScreen.js` - Pantalla listar cuentas
- `src/screens/AccountFormScreen.js` - Formulario crear/editar cuenta
- `src/services/accountService.js` - CRUD de cuentas en Firestore

#### Funcionalidades a implementar:
🔄 Crear cuenta (Efectivo, Tarjeta, Cuenta Bancaria, etc.)  
🔄 Editar nombre de cuenta  
🔄 Eliminar cuenta (solo si no tiene transacciones)  
🔄 Mostrar saldo actual por cuenta  
🔄 Cálculo dinámico: ingresos - gastos  
🔄 Validación: no eliminar cuenta con transacciones activas  
🔄 Mostrar listado de cuentas en HomeScreen

#### Commits sugeridos:
```
1. feat(accounts): Crear AccountsScreen y AccountFormScreen
2. feat(accounts): Implementar CRUD de cuentas en Firestore
3. feat(accounts): Validar eliminación de cuentas con transacciones
4. feat(accounts): Mostrar saldos dinámicos en AccountsScreen
```

---

### **PERSONA 4: Presupuestos por Categoría (10%)**
**Responsable:** Sistema de presupuestos mensuales con alertas visuales

#### Archivos a crear:
- `src/screens/BudgetScreen.js` - Pantalla de presupuestos
- `src/screens/BudgetFormScreen.js` - Formulario crear/editar presupuesto
- `src/services/budgetService.js` - CRUD de presupuestos

#### Funcionalidades a implementar:
🔄 Definir límite de gasto mensual por categoría  
🔄 Barra de progreso visual (% consumido)  
🔄 Indicador de alerta al superar 80% del presupuesto  
🔄 Indicador de alerta al superar 100% del presupuesto  
🔄 Reset automático mensual de presupuestos  
🔄 Mostrar gasto actual vs límite por categoría  
🔄 Integración con TransactionsScreen para validar límites

#### Commits sugeridos:
```
1. feat(budget): Crear BudgetScreen y BudgetFormScreen
2. feat(budget): Implementar CRUD de presupuestos
3. feat(budget): Agregar barras de progreso y alertas visuales
4. feat(budget): Implementar reset mensual automático
```

---

### **PERSONA 5: Dashboard & Estadísticas Visuales (15%)**
**Responsable:** Resumen financiero con gráficos

#### Archivos a crear:
- `src/screens/HomeScreen.js` (MEJORAR) - Dashboard principal
- `src/components/DashboardChart.js` - Componente para gráficas
- `src/services/dashboardService.js` - Cálculos de estadísticas

#### Funcionalidades a implementar:
🔄 Balance general del mes (total ingresos, total gastos, saldo neto)  
🔄 Desglose de gastos por categoría con porcentaje  
🔄 Saldo actual de cada cuenta  
🔄 Gráfica de barras, torta o línea (recomendado: Pie Chart para categorías)  
🔄 Resumen visual del mes actual  
🔄 Diseño limpio y coherente con UI/UX  
🔄 Integración con AccountsScreen y presupuestos  

#### Commits sugeridos:
```
1. feat(dashboard): Crear HomeScreen con resumen mensual
2. feat(dashboard): Implementar gráfica de gastos por categoría
3. feat(dashboard): Agregar saldos de cuentas al dashboard
4. feat(dashboard): Mejorar UI/UX de HomeScreen
```

---

### **PUNTOS EXTRA OPCIONALES (hasta +1.5 puntos adicionales)**

#### **E1: Autenticación con Google Sign-In (+0.5 pts)**
Archivos:
- `src/screens/LoginScreen.js` (modificar)
- `src/services/firebaseConfig.js` (modificar)

Implementación:
🔄 Agregar botón "Iniciar sesión con Google"  
🔄 Usar Firebase Google Authentication  
🔄 Usuario autenticado con Google accede a todas las funcionalidades  

Commits:
```
feat(auth): Implementar Google Sign-In en LoginScreen
```

#### **E2: Exportación de reportes (PDF/CSV) (+0.5 pts)**
Archivos:
- `src/screens/ReportsScreen.js` (nuevo)
- `src/services/reportService.js` (nuevo)

Implementación:
🔄 Generar reporte mensual en PDF o CSV  
🔄 Incluir resumen de transacciones por categoría  
🔄 Incluir foto de recibo (si se implementa)  
🔄 Compartir o descargar el reporte  

Commits:
```
feat(reports): Crear ReportsScreen y exportación PDF/CSV
feat(reports): Agregar foto de recibo a transacciones
```

#### **E3: Modo oscuro/claro con persistencia (+0.5 pts)**
Archivos:
- `src/context/ThemeContext.js` (nuevo)
- Modificar todos los StyleSheet

Implementación:
🔄 Permitir cambiar entre modo oscuro y claro  
🔄 Persistir preferencia con AsyncStorage  
🔄 Aplicar automáticamente al reiniciar la app  
🔄 Todos los componentes respetan el tema  

Commits:
```
feat(theme): Crear ThemeContext para modo oscuro/claro
feat(theme): Aplicar tema en todas las pantallas
```

---

## 📁 Estructura de Archivos

```
Desafio_3-Finance-app/
├── src/
│   ├── context/
│   │   └── AuthContext.js                    [PERSONA 1]
│   │   └── ThemeContext.js                   [EXTRA 3 - opcional]
│   ├── screens/
│   │   ├── LoginScreen.js                    [PERSONA 1]
│   │   ├── RegisterScreen.js                 [PERSONA 1]
│   │   ├── HomeScreen.js                     [PERSONA 5 - mejorar]
│   │   ├── TransactionsScreen.js             [PERSONA 2]
│   │   ├── TransactionFormScreen.js          [PERSONA 2]
│   │   ├── AccountsScreen.js                 [PERSONA 3 - crear]
│   │   ├── AccountFormScreen.js              [PERSONA 3 - crear]
│   │   ├── BudgetScreen.js                   [PERSONA 4 - crear]
│   │   ├── BudgetFormScreen.js               [PERSONA 4 - crear]
│   │   └── ReportsScreen.js                  [EXTRA 2 - opcional]
│   ├── services/
│   │   ├── firebaseConfig.js                 [PERSONA 1]
│   │   ├── transactionService.js             [PERSONA 2]
│   │   ├── accountService.js                 [PERSONA 3 - crear]
│   │   ├── budgetService.js                  [PERSONA 4 - crear]
│   │   ├── dashboardService.js               [PERSONA 5 - crear]
│   │   └── reportService.js                  [EXTRA 2 - opcional]
│   ├── navigation/
│   │   ├── RootNavigation.js                 [PERSONA 1]
│   │   ├── AuthStack.js                      [PERSONA 1]
│   │   └── AppTabs.js                        [PERSONA 2]
│   └── components/
│       └── DashboardChart.js                 [PERSONA 5 - crear]
├── App.js                                    [PERSONA 1]
├── app.json
├── package.json
├── eas.json
└── index.js
```

---

## 🔄 Flujo de Datos

```
AuthContext (Persona 1)
    ↓
RootNavigation (Persona 1)
    ├── AuthStack (Login/Register) [Persona 1]
    └── AppTabs (Home + Transacciones) [Personas 2, 3, 4, 5]
        ├── HomeScreen (Dashboard) [Persona 5]
        │   ├── Saldos de Cuentas [Persona 3]
        │   ├── Balance del Mes [Persona 5]
        │   └── Gráficas [Persona 5]
        └── TransactionsStack [Persona 2]
            ├── TransactionsScreen (Filtros) [Persona 2]
            └── TransactionFormScreen (CRUD) [Persona 2]
```

---

## 💾 Base de Datos (Firestore)

### Colecciones necesarias:

1. **users** - Información de usuarios
2. **accounts** - Cuentas por usuario [Persona 3]
3. **transactions** - Transacciones [Persona 2]
4. **categories** - Categorías predefinidas
5. **budgets** - Presupuestos mensuales [Persona 4]

---

## 🎨 Estándares de Código

- **Estilo:** React Hooks, Context API
- **Firebase:** Firestore para datos, Auth para autenticación
- **Navegación:** React Navigation v6+
- **Estado Local:** useState
- **Estado Global:** useContext
- **Validaciones:** En pantallas y servicios
- **Errores:** Manejo con try-catch y Alert.alert()

---

## 📝 Notas Importantes

- Firebase ya está configurado en `firebaseConfig.js`
- Todas las transacciones deben recalcular el saldo de la cuenta
- Los presupuestos se resetean automáticamente el 1º de cada mes
- El dashboard debe actualizarse al enfocar la pantalla (listener en focus)
- Las categorías vienen de Firestore pero pueden ser predefinidas

---

## 🚀 Próximos Pasos

1. **Persona 3:** Crear AccountsScreen y AccountFormScreen
2. **Persona 4:** Crear BudgetScreen y budgetService
3. **Persona 5:** Mejorar HomeScreen con gráficas
4. **Puntos Extra:** Implementar Google Sign-In o reportes en PDF

---

**Fecha de entrega:** Viernes 22 de Mayo de 2026 a las 11:59 PM  
**Grupos:** 3-5 integrantes  
**Evaluación:** 70% grupal + 30% individual
