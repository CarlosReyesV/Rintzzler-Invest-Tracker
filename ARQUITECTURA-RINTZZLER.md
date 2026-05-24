# Arquitectura Técnica: Rintzzler-Invest-Tracker
## Versión Final - Mayo 2026

---

## 1. Stack Tecnológico

| Capa | Tecnología | Justificación |
|------|-----------|---------------|
| **Frontend** | React 18 + TypeScript 5 + Vite 5 | Compilación ultrarrápida, desarrollo local sin fricción. |
| **Backend** | Node.js 20 LTS + Express.js | Servidor minimalista para API REST y orquestación Gemini. |
| **Base de Datos** | JSON (archivo local `portfolio.json`) | Soberanía de datos, sin dependencias externas. |
| **IA/Analytics** | Google Generative AI SDK + **Gemini 2.5 Flash** + Structured Outputs | Modelo rápido (2025), Structured JSON = zero regex parsing. |
| **State Management** | React Context API + `useReducer()` | Nativo, cero overhead. |
| **Testing** | Vitest + React Testing Library | Stack moderno. |
| **Dev Environment** | `npm run dev` con proxy Vite | Backend + Frontend simultáneamente. |

---

## 2. Estructura de Carpetas

```
Rintzzler-Invest-Tracker/
├── src/
│   ├── backend/
│   │   ├── main.ts             # Entry point Express
│   │   ├── api/
│   │   │   ├── portfolio.routes.ts
│   │   │   ├── analysis.routes.ts
│   │   │   └── health.routes.ts
│   │   ├── services/
│   │   │   ├── portfolioService.ts    # Lectura/escritura JSON
│   │   │   ├── geminiService.ts       # Structured Outputs
│   │   │   └── allocationService.ts
│   │   └── types/
│   │       └── index.ts
│   │
│   ├── frontend/
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   ├── context/
│   │   │   └── PortfolioContext.tsx   # Context API nativa
│   │   ├── components/
│   │   │   ├── Dashboard.tsx
│   │   │   ├── BalanceInput.tsx
│   │   │   ├── AllocationTree.tsx
│   │   │   └── ReportViewer.tsx
│   │   ├── hooks/
│   │   │   └── usePortfolio.ts
│   │   └── styles/
│   │       └── globals.css
│   │
│   └── shared/
│       └── types.ts
│
├── data/
│   └── portfolio.json
│
├── .env.example
├── .env.local (gitignored)
├── package.json
├── tsconfig.json
├── vite.config.ts
├── vitest.config.ts
└── README.md
```

---

## 3. Modelo de Datos (TypeScript)

```typescript
// src/shared/types.ts

export interface Asset {
  id: string;
  name: string;
  institution: string;
  type: "bonds" | "savings" | "stocks" | "crypto" | "other";
  currentBalance: number;
  currency: "USD" | "MXN";
  lastUpdated: string;  // ISO8601
  notes?: string;
}

export interface AllocationLayer {
  id: string;
  name: string;
  description: string;
  targetPercentage: number;
  riskProfile: "conservative" | "moderate" | "aggressive";
  assets: Asset[];
  currentValue: number;
  lastRebalanced: string;  // ISO8601
}

export interface Portfolio {
  id: string;
  userId: "personal";
  totalValue: number;
  baseCurrency: "USD" | "MXN";
  layers: AllocationLayer[];
  createdAt: string;  // ISO8601
  updatedAt: string;  // ISO8601
  metadata: {
    version: "1.0";
    backupHash: string;
  };
}

export interface FinancialReport {
  id: string;
  generatedAt: string;  // ISO8601
  portfolioSnapshot: Portfolio;
  analysis: {
    summary: string;
    riskAssessment: string;
    recommendations: string[];
    nextActions: string[];
  };
  tokenUsage: {
    inputTokens: number;
    outputTokens: number;
  };
}
```

---

## 4. Backend: Gemini Service con Structured Outputs

```typescript
// src/backend/services/geminiService.ts
import { GoogleGenerativeAI, Type, Schema } from '@google/generative-ai';
import { Portfolio, FinancialReport } from '../../shared/types';
import { v4 as uuidv4 } from 'uuid';

const genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY!);

// Esquema estricto que Gemini DEBE seguir
const analysisSchema: Schema = {
  type: Type.OBJECT,
  properties: {
    summary: {
      type: Type.STRING,
      description: "Resumen ejecutivo claro y conciso del estado actual del portafolio.",
    },
    riskAssessment: {
      type: Type.STRING,
      description: "Evaluación del perfil de riesgo actual basado en la distribución de capas.",
    },
    recommendations: {
      type: Type.ARRAY,
      items: { type: Type.STRING },
      description: "Lista de 3 a 4 recomendaciones concretas y numéricas de rebalanceo.",
    },
    nextActions: {
      type: Type.ARRAY,
      items: { type: Type.STRING },
      description: "Pasos inmediatos y accionables que el usuario debe ejecutar.",
    },
  },
  required: ["summary", "riskAssessment", "recommendations", "nextActions"],
};

export async function analyzePortfolio(portfolio: Portfolio): Promise<FinancialReport> {
  const model = genAI.getGenerativeModel({
    model: 'gemini-2.5-flash',
    generationConfig: {
      responseMimeType: "application/json",
      responseSchema: analysisSchema,
    },
  });

  const prompt = buildAnalysisPrompt(portfolio);

  try {
    const result = await model.generateContent(prompt);
    const text = result.response.text();

    // Structured Outputs garantiza JSON válido
    const parsedAnalysis = JSON.parse(text);

    const report: FinancialReport = {
      id: uuidv4(),
      generatedAt: new Date().toISOString(),
      portfolioSnapshot: portfolio,
      analysis: parsedAnalysis,
      tokenUsage: {
        inputTokens: result.response.usageMetadata?.promptTokenCount || 0,
        outputTokens: result.response.usageMetadata?.candidatesTokenCount || 0,
      },
    };

    return report;
  } catch (error) {
    throw new Error(`Gemini API Error: ${(error as Error).message}`);
  }
}

function buildAnalysisPrompt(portfolio: Portfolio): string {
  const layersText = portfolio.layers
    .map((layer) => {
      const assetsText = layer.assets
        .map((a) => `- ${a.name} (${a.institution}): ${a.currentBalance} ${a.currency}`)
        .join('\n');
      return `Capa: ${layer.name} | Target: ${layer.targetPercentage}% | Riesgo: ${layer.riskProfile}\nValor Actual: ${layer.currentValue}\nActivos:\n${assetsText}`;
    })
    .join('\n\n');

  return `
Actúa como un asesor financiero experto y estratega de inversión defensiva.
Analiza la distribución del siguiente portafolio personal y genera el reporte estructurado.

Valor Total del Portafolio: ${portfolio.totalValue} ${portfolio.baseCurrency}
Distribución por capas y activos:
${layersText}

Proporciona análisis accionable y enfocado en minimizar riesgo manteniendo crecimiento.
`;
}
```

---

## 5. Vite Config (Con Proxy)

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: {
    proxy: {
      '/api': 'http://localhost:3000',
    },
  },
});
```

---

## 6. Context API (React Nativo)

```typescript
// src/frontend/context/PortfolioContext.tsx
import React, { createContext, useReducer, useCallback, ReactNode } from 'react';
import { Portfolio, FinancialReport } from '../../shared/types';

type PortfolioContextType = {
  portfolio: Portfolio | null;
  loading: boolean;
  error: string | null;
  report: FinancialReport | null;
  updateBalance: (assetId: string, newBalance: number) => Promise<void>;
  generateReport: () => Promise<void>;
  clearError: () => void;
};

export const PortfolioContext = createContext<PortfolioContextType | undefined>(undefined);

type State = {
  portfolio: Portfolio | null;
  loading: boolean;
  error: string | null;
  report: FinancialReport | null;
};

type Action =
  | { type: 'SET_LOADING'; payload: boolean }
  | { type: 'SET_PORTFOLIO'; payload: Portfolio }
  | { type: 'SET_ERROR'; payload: string | null }
  | { type: 'SET_REPORT'; payload: FinancialReport }
  | { type: 'CLEAR_ERROR' };

const initialState: State = {
  portfolio: null,
  loading: false,
  error: null,
  report: null,
};

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'SET_LOADING':
      return { ...state, loading: action.payload };
    case 'SET_PORTFOLIO':
      return { ...state, portfolio: action.payload, error: null };
    case 'SET_ERROR':
      return { ...state, error: action.payload, loading: false };
    case 'SET_REPORT':
      return { ...state, report: action.payload };
    case 'CLEAR_ERROR':
      return { ...state, error: null };
    default:
      return state;
  }
}

export function PortfolioProvider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(reducer, initialState);

  const updateBalance = useCallback(async (assetId: string, newBalance: number) => {
    dispatch({ type: 'SET_LOADING', payload: true });
    try {
      const res = await fetch(`/api/portfolio/assets/${assetId}/balance`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ balance: newBalance }),
      });
      if (!res.ok) throw new Error('Failed to update balance');
      const portfolio = await res.json();
      dispatch({ type: 'SET_PORTFOLIO', payload: portfolio });
    } catch (err) {
      dispatch({ type: 'SET_ERROR', payload: (err as Error).message });
    }
  }, []);

  const generateReport = useCallback(async () => {
    dispatch({ type: 'SET_LOADING', payload: true });
    try {
      const res = await fetch(`/api/analysis/generate-report`, {
        method: 'POST',
      });
      if (!res.ok) throw new Error('Failed to generate report');
      const report = await res.json();
      dispatch({ type: 'SET_REPORT', payload: report });
    } catch (err) {
      dispatch({ type: 'SET_ERROR', payload: (err as Error).message });
    }
  }, []);

  const clearError = useCallback(() => {
    dispatch({ type: 'CLEAR_ERROR' });
  }, []);

  return (
    <PortfolioContext.Provider
      value={{
        portfolio: state.portfolio,
        loading: state.loading,
        error: state.error,
        report: state.report,
        updateBalance,
        generateReport,
        clearError,
      }}
    >
      {children}
    </PortfolioContext.Provider>
  );
}

export function usePortfolio(): PortfolioContextType {
  const context = React.useContext(PortfolioContext);
  if (!context) {
    throw new Error('usePortfolio must be used within PortfolioProvider');
  }
  return context;
}
```

---

## 7. Package.json (Actualizado)

```json
{
  "name": "rintzzler-invest-tracker",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "concurrently \"npm:dev:backend\" \"npm:dev:frontend\"",
    "dev:backend": "tsx watch src/backend/main.ts",
    "dev:frontend": "vite",
    "build": "npm run build:backend && npm run build:frontend",
    "build:backend": "tsc --project tsconfig.backend.json",
    "build:frontend": "vite build",
    "preview": "vite preview",
    "test": "vitest",
    "type-check": "tsc --noEmit"
  },
  "dependencies": {
    "express": "^4.19.0",
    "dotenv": "^16.4.0",
    "@google/generative-ai": "^0.4.0",
    "uuid": "^9.0.0",
    "react": "^18.3.0",
    "react-dom": "^18.3.0"
  },
  "devDependencies": {
    "typescript": "^5.4.0",
    "vite": "^5.2.0",
    "@vitejs/plugin-react": "^4.3.0",
    "vitest": "^1.6.0",
    "react-testing-library": "^14.2.0",
    "@types/node": "^20.12.0",
    "@types/react": "^18.3.0",
    "@types/react-dom": "^18.3.0",
    "@types/express": "^4.17.21",
    "@types/uuid": "^9.0.0",
    "tsx": "^4.7.0",
    "concurrently": "^8.2.0"
  }
}
```

---

## 8. Setup Rápido

```bash
# 1. Navegar a la carpeta del proyecto
cd Rintzzler-Invest-Tracker

# 2. Instalar dependencias
npm install

# 3. Configurar variables de entorno
cp .env.example .env.local
# Editar .env.local y agregar:
# GEMINI_API_KEY=tu_clave_aqui

# 4. Ejecutar en modo desarrollo (ambos procesos simultáneamente)
npm run dev

# Frontend: http://localhost:5173
# Backend: http://localhost:3000
# Proxy: /api/* → http://localhost:3000
```

---

## 9. Resumen de Ajustes Finales

✅ **Gemini Structured Outputs** - JSON garantizado, sin regex  
✅ **Gemini 2.5 Flash** - Modelo rápido y preciso  
✅ **ISO8601 → string** - TypeScript compatible  
✅ **@types/uuid instalado** - Compilación limpia  
✅ **Vite proxy configurado** - CORS + desarrollo sin fricción  
✅ **Context API nativa** - Cero dependencias de estado  
✅ **Sin Docker** - `npm run dev` = todo  

**Listo para implementar. ¿Comenzamos?**
