// File: src/types.ts

// Interface for a bank account
export interface Account {
  id: string;
  name: string; // e.g., "Primary Checking"
  type: 'checking' | 'savings' | 'credit' | 'loan';
  balance: number;
  availableBalance?: number; // Especially for credit cards
  mask: string; // Last 4 digits, e.g., "...4321"
}

// Interface for a transaction
export interface Transaction {
  id: string;
  date: string; // ISO string for simplicity
  amount: number; // Negative for debits, positive for credits
  merchant: string;
  category: string;
  pending: boolean;
  accountId: string;
}

// Interface for the user's financial summary
export interface FinancialSummary {
  totalAssets: number;
  totalLiabilities: number;
  netWorth: number;
}

// Union type for the different widget types
export type WidgetType = 'spending' | 'bills' | 'savings' | 'security';

// Base interface for a widget
export interface DashboardWidget {
  id: string;
  type: WidgetType;
  enabled: boolean;
}

// File: src/api/mockDataService.ts
import { Account, Transaction, FinancialSummary } from '../types';

// Mock data
const mockAccounts: Account[] = [
  { id: '1', name: 'Primary Checking', type: 'checking', balance: 12570.42, mask: '4311' },
  { id: '2', name: 'Savings Account', type: 'savings', balance: 25500.85, mask: '2398' },
  { id: '3', name: 'Salim Credit Card', type: 'credit', balance: -1250.50, availableBalance: 8750.00, mask: '6721' },
];

const mockTransactions: Transaction[] = [
  { id: '101', date: '2023-10-27T00:00:00Z', amount: -12.50, merchant: 'Cloud Coffee', category: 'Dining', pending: false, accountId: '1' },
  { id: '102', date: '2023-10-26T00:00:00Z', amount: -89.24, merchant: 'Grocery World', category: 'Groceries', pending: false, accountId: '1' },
  { id: '103', date: '2023-10-25T00:00:00Z', amount: 2500.00, merchant: 'Freelance Client Inc.', category: 'Income', pending: true, accountId: '1' }, // Pending deposit
  { id: '104', date: '2023-10-24T00:00:00Z', amount: -45.00, merchant: 'StreamFlix', category: 'Entertainment', pending: false, accountId: '3' },
];

// Simulate API calls with delays
export const fetchAccounts = (): Promise<Account[]> => {
  return new Promise((resolve) => setTimeout(() => resolve(mockAccounts), 600));
};

export const fetchTransactions = (limit?: number): Promise<Transaction[]> => {
  const data = limit ? mockTransactions.slice(0, limit) : mockTransactions;
  return new Promise((resolve) => setTimeout(() => resolve(data), 800));
};

export const fetchFinancialSummary = (): Promise<FinancialSummary> => {
  const totalAssets = mockAccounts.filter(a => a.balance > 0).reduce((sum, acc) => sum + acc.balance, 0);
  const totalLiabilities = Math.abs(mockAccounts.filter(a => a.balance < 0).reduce((sum, acc) => sum + acc.balance, 0));
  const netWorth = totalAssets - totalLiabilities;

  return new Promise((resolve) => setTimeout(() => resolve({ totalAssets, totalLiabilities, netWorth }), 500));
};
// File: src/components/widgets/SpendingInsightsWidget.tsx
import React from 'react';
import { Transaction } from '../../types';

interface Props {
  transactions: Transaction[];
}

const SpendingInsightsWidget: React.FC<Props> = ({ transactions }) => {
  // Simple function to calculate spending by category
  const getSpendingByCategory = () => {
    const spending = transactions.filter(t => t.amount < 0 && !t.pending);
    const categoryMap: { [key: string]: number } = {};

    spending.forEach(t => {
      const category = t.category;
      categoryMap[category] = (categoryMap[category] || 0) + Math.abs(t.amount);
    });

    return Object.entries(categoryMap).map(([name, value]) => ({ name, value }));
  };

  const data = getSpendingByCategory();

  return (
    <div className="widget-card">
      <h3>Monthly Spending</h3>
      {data.length > 0 ? (
        <ul className="spending-list">
          {data.map((item, index) => (
            <li key={index} className="spending-category">
              <span className="category-name">{item.name}</span>
              <span className="category-amount">${item.value.toFixed(2)}</span>
            </li>
          ))}
        </ul>
      ) : (
        <p>No spending data available for this period.</p>
      )}
      <button className="btn-text">View Full Report</button>
    </div>
  );
};

export default SpendingInsightsWidget;
