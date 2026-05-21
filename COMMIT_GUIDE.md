# 📌 Guía de Commits por Persona

Esta guía te ayudará a organizar los commits de manera clara para cada persona del equipo, facilitando la evaluación individual.

---

## 👤 PERSONA 1: Autenticación & Configuración

### Archivos asignados:
```
src/context/AuthContext.js
src/screens/LoginScreen.js
src/screens/RegisterScreen.js
src/services/firebaseConfig.js
src/navigation/RootNavigation.js
src/navigation/AuthStack.js
App.js
```

### Commits sugeridos:

```bash
# Commit 1: Configuración de Firebase
git add src/services/firebaseConfig.js
git commit -m "feat(auth): Configurar Firebase con autenticación y Firestore"

# Commit 2: AuthContext
git add src/context/AuthContext.js
git commit -m "feat(auth): Crear AuthContext con persistencia en AsyncStorage"

# Commit 3: Pantallas de autenticación
git add src/screens/LoginScreen.js src/screens/RegisterScreen.js
git commit -m "feat(auth): Implementar LoginScreen y RegisterScreen con validaciones"

# Commit 4: Navegación
git add src/navigation/RootNavigation.js src/navigation/AuthStack.js App.js
git commit -m "feat(auth): Configurar navegación condicional según estado de autenticación"

# Commit 5: Mejoras finales
git add src/context/AuthContext.js
git commit -m "feat(auth): Integrar inicialización de categorías al login"
```

---

## 👤 PERSONA 2: Transacciones CRUD

### Archivos asignados:
```
src/screens/TransactionsScreen.js
src/screens/TransactionFormScreen.js
src/services/transactionService.js
```

### Commits sugeridos:

```bash
# Commit 1: Lista de transacciones
git add src/screens/TransactionsScreen.js
git commit -m "feat(transactions): Crear TransactionsScreen con FlatList"

# Commit 2: Formulario crear/editar
git add src/screens/TransactionFormScreen.js
git commit -m "feat(transactions): Implementar formulario de transacciones (crear/editar)"

# Commit 3: CRUD en Firestore
git add src/services/transactionService.js
git commit -m "feat(transactions): Implementar CRUD de transacciones en Firestore con actualización de saldo"

# Commit 4: Filtros
git add src/screens/TransactionsScreen.js
git commit -m "feat(transactions): Agregar filtros por categoría, cuenta y tipo"

# Commit 5: Delete con confirmación
git add src/screens/TransactionsScreen.js src/services/transactionService.js
git commit -m "feat(transactions): Implementar eliminación con diálogo de confirmación"
```

---

## 👤 PERSONA 3: Cuentas Múltiples

### Archivos asignados:
```
src/screens/AccountsScreen.js
src/screens/AccountFormScreen.js
src/services/accountService.js
```

### Commits sugeridos:

```bash
# Commit 1: Pantalla de cuentas
git add src/screens/AccountsScreen.js
git commit -m "feat(accounts): Crear AccountsScreen con listado de cuentas"

# Commit 2: Formulario de cuentas
git add src/screens/AccountFormScreen.js
git commit -m "feat(accounts): Implementar AccountFormScreen para crear/editar cuentas"

# Commit 3: CRUD de cuentas
git add src/services/accountService.js
git commit -m "feat(accounts): Implementar CRUD de cuentas en Firestore"

# Commit 4: Balance dinámico
git add src/services/accountService.js src/screens/AccountsScreen.js
git commit -m "feat(accounts): Calcular balance dinámico con actualización en tiempo real"

# Commit 5: Validaciones
git add src/services/accountService.js
git commit -m "feat(accounts): Agregar validaciones para eliminar solo cuentas sin transacciones"
```

---

## 👤 PERSONA 4: Presupuestos por Categoría

### Archivos asignados:
```
src/screens/BudgetScreen.js
src/screens/BudgetFormScreen.js
src/services/budgetService.js
```

### Commits sugeridos:

```bash
# Commit 1: Pantalla de presupuestos
git add src/screens/BudgetScreen.js
git commit -m "feat(budget): Crear BudgetScreen con listado de presupuestos"

# Commit 2: Formulario de presupuestos
git add src/screens/BudgetFormScreen.js
git commit -m "feat(budget): Implementar BudgetFormScreen para crear/editar presupuestos"

# Commit 3: CRUD de presupuestos
git add src/services/budgetService.js
git commit -m "feat(budget): Implementar CRUD de presupuestos en Firestore"

# Commit 4: Barras de progreso
git add src/screens/BudgetScreen.js
git commit -m "feat(budget): Agregar barras de progreso visual para presupuestos"

# Commit 5: Alertas
git add src/screens/BudgetScreen.js src/services/budgetService.js
git commit -m "feat(budget): Implementar alertas visuales al 80% y 100% del presupuesto"
```

---

## 👤 PERSONA 5: Dashboard & Estadísticas

### Archivos asignados:
```
src/screens/HomeScreen.js
src/services/dashboardService.js
src/components/DashboardChart.js
```

### Commits sugeridos:

```bash
# Commit 1: Dashboard base
git add src/screens/HomeScreen.js
git commit -m "feat(dashboard): Mejorar HomeScreen con resumen mensual"

# Commit 2: Servicios de estadísticas
git add src/services/dashboardService.js
git commit -m "feat(dashboard): Crear dashboardService con cálculos de estadísticas"

# Commit 3: Componentes de gráficas
git add src/components/DashboardChart.js
git commit -m "feat(dashboard): Implementar componentes para gráficas (Pie, Bar, StatCard)"

# Commit 4: Integración de gráficas
git add src/screens/HomeScreen.js src/components/DashboardChart.js
git commit -m "feat(dashboard): Integrar gráficas de gastos por categoría"

# Commit 5: Finalización UI/UX
git add src/screens/HomeScreen.js
git commit -m "feat(dashboard): Mejorar UI/UX con acciones rápidas y información del usuario"
```

---

## 🔧 Archivos Compartidos / Base (Alguien puede hacer primer commit)

```bash
# Commit inicial
git add README.md IMPLEMENTATION_SUMMARY.md COMMIT_GUIDE.md
git commit -m "docs: Agregar documentación del proyecto"

git add package.json eas.json app.json index.js
git commit -m "chore: Configuración inicial del proyecto Expo"

git add src/services/firebaseConfig.js
git commit -m "feat(config): Configurar Firebase"

git add src/context/AuthContext.js
git commit -m "feat(context): Crear AuthContext base"

git add src/navigation/RootNavigation.js
git commit -m "feat(navigation): Configurar navegación raíz"

git add src/services/categoryService.js
git commit -m "feat(services): Crear servicio de categorías con inicialización"
```

---

## 📋 Checklist de Commits

### Persona 1 (5 commits)
- [ ] Commit: Firebase Config
- [ ] Commit: AuthContext
- [ ] Commit: Login/Register Screens
- [ ] Commit: Navigation Setup
- [ ] Commit: Auth Integration

### Persona 2 (5 commits)
- [ ] Commit: TransactionsScreen
- [ ] Commit: TransactionFormScreen
- [ ] Commit: Transaction Service CRUD
- [ ] Commit: Filtros
- [ ] Commit: Delete & Confirmation

### Persona 3 (5 commits)
- [ ] Commit: AccountsScreen
- [ ] Commit: AccountFormScreen
- [ ] Commit: Account Service CRUD
- [ ] Commit: Dynamic Balance
- [ ] Commit: Validations

### Persona 4 (5 commits)
- [ ] Commit: BudgetScreen
- [ ] Commit: BudgetFormScreen
- [ ] Commit: Budget Service CRUD
- [ ] Commit: Progress Bars
- [ ] Commit: Alerts (80% & 100%)

### Persona 5 (5 commits)
- [ ] Commit: Improved HomeScreen
- [ ] Commit: Dashboard Service
- [ ] Commit: Chart Components
- [ ] Commit: Charts Integration
- [ ] Commit: UI/UX Polish

**Total: 25+ commits individuales**

---

## 🚀 Cómo Hacer los Commits

### 1. Actualizar archivo:
```bash
git status  # Ver qué cambió
```

### 2. Agregar archivos:
```bash
git add archivo1.js archivo2.js  # Agregar múltiples
# o
git add src/screens/LoginScreen.js  # Un archivo completo
```

### 3. Hacer commit:
```bash
git commit -m "feat(auth): Descripción clara de lo que hiciste"
```

### 4. Formato de commits:
```
feat(scope): descripción          # Nueva feature
fix(scope): descripción           # Bugfix
refactor(scope): descripción      # Refactoring
docs(scope): descripción          # Documentación
chore(scope): descripción         # Cambios de configuración
```

### 5. Ejemplos reales:
```bash
git commit -m "feat(auth): Implementar validación de email en LoginScreen"
git commit -m "fix(transactions): Corregir actualización de balance"
git commit -m "refactor(accounts): Mejorar estructura de AccountsScreen"
git commit -m "docs(budget): Agregar comentarios en budgetService"
```

---

## 📊 Distribución de Trabajo

| Persona | Commits | Archivos | Puntos | Estimado |
|---------|---------|----------|--------|----------|
| 1 | 5 | 7 | 10 | 3 horas |
| 2 | 5 | 3 | 45 | 5 horas |
| 3 | 5 | 3 | 15 | 4 horas |
| 4 | 5 | 3 | 10 | 3 horas |
| 5 | 5 | 3 | 15 | 4 horas |
| **Total** | **25+** | **20** | **95** | **19 horas** |

---

## ⏰ Cronograma Sugerido

- **Día 1:** Persona 1 (Base + Auth)
- **Día 2:** Persona 2 (Transacciones)
- **Día 3:** Persona 3 (Cuentas)
- **Día 4:** Persona 4 (Presupuestos)
- **Día 5:** Persona 5 (Dashboard) + Pulido final

**Entrega:** Viernes 22 de Mayo antes de las 11:59 PM

---

## 🎯 Tips para Commits Efectivos

1. **Commits pequeños y enfocados** - Un cambio = un commit
2. **Mensajes claros** - Describe QUÉ y POR QUÉ, no CÓMO
3. **Commits frecuentes** - Mejor tener muchos que pocos grandes
4. **Prueba antes de hacer commit** - Asegúrate que funcione
5. **No mezcles archivos sin relación** - Mantén cambios coherentes

---

## ✅ Verificación Final

Antes de hacer push al repositorio:

```bash
# Ver el log de commits
git log --oneline

# Verificar que todo está en el último commit
git status

# Revisar cambios pendientes
git diff

# Finalmente, push
git push origin main
```

---

¡Éxito con los commits! 🚀
