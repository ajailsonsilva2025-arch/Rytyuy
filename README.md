import React, { useState, useMemo } from 'react';
import { BarChart, Bar, PieChart, Pie, Cell, XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer, LineChart, Line } from 'recharts';
import { generateHistoricalData, getStatistics, getSequencePatterns, getLastRounds } from '../utils/generateHistoricalData';
import { analyzePatterns, calculateDistribution, predictNextRound } from '../utils/baccaratAnalyzer';
import { StatisticsPanel } from './StatisticsPanel';
import { PatternAnalyzer } from './PatternAnalyzer';

export const Dashboard = () => {
  const [historicalData] = useState(() => generateHistoricalData(1000));
  
  const statistics = useMemo(() => getStatistics(historicalData), [historicalData]);
  const sequences = useMemo(() => getSequencePatterns(historicalData), [historicalData]);
  const lastRounds = useMemo(() => getLastRounds(historicalData, 5), [historicalData]);
  const patterns = useMemo(() => analyzePatterns(historicalData), [historicalData]);
  const prediction = useMemo(() => predictNextRound(historicalData), [historicalData]);
  const distribution = useMemo(() => calculateDistribution(historicalData), [historicalData]);
  
  // Dados para gráficos
  const pieData = [
    { name: 'Banker', value: statistics.bankerWins },
    { name: 'Player', value: statistics.playerWins }
  ];
  
  const barData = [
    { name: 'Banker', wins: statistics.bankerWins, percentage: parseFloat(statistics.bankerPercentage) },
    { name: 'Player', wins: statistics.playerWins, percentage: parseFloat(statistics.playerPercentage) }
  ];
  
  // Dados para gráfico de distribuição por sequências
  const sequenceData = sequences.slice(0, 10).map(seq => ({
    name: `${seq.result} ×${seq.count}`,
    frequency: seq.count
  }));
  
  const COLORS = ['#8884d8', '#82ca9d'];
  
  return (
    <div className="dashboard">
      <header className="dashboard-header">
        <h1>🎰 Baccarat Statistical Analyzer</h1>
        <p>Análise Estatística Educacional - Sem Valor Preditivo Real</p>
      </header>
      
      <StatisticsPanel statistics={statistics} />
      
      <div className="charts-container">
        <div className="chart-box">
          <h3>Distribuição de Resultados (Pizza)</h3>
          <ResponsiveContainer width="100%" height={300}>
            <PieChart>
              <Pie
                data={pieData}
                cx="50%"
                cy="50%"
                labelLine={false}
                label={({ name, percent }) => `${name}: ${(percent * 100).toFixed(1)}%`}
                outerRadius={80}
                fill="#8884d8"
                dataKey="value"
              >
                {pieData.map((entry, index) => (
                  <Cell key={`cell-${index}`} fill={COLORS[index % COLORS.length]} />
                ))}
              </Pie>
              <Tooltip />
            </PieChart>
          </ResponsiveContainer>
        </div>
        
        <div className="chart-box">
          <h3>Wins por Lado (Barras)</h3>
          <ResponsiveContainer width="100%" height={300}>
            <BarChart data={barData}>
              <CartesianGrid strokeDasharray="3 3" />
              <XAxis dataKey="name" />
              <YAxis />
              <Tooltip />
              <Legend />
              <Bar dataKey="wins" fill="#8884d8" />
            </BarChart>
          </ResponsiveContainer>
        </div>
      </div>
      
      <PatternAnalyzer lastRounds={lastRounds} sequences={sequences} />
      
      <div className="prediction-box">
        <h2>📈 Análise de Tendência Recente</h2>
        <div className="prediction-content">
          <div className="prediction-result">
            <p><strong>Sugestão baseada em recência:</strong> {prediction.suggestion}</p>
            <p><strong>Status:</strong> {prediction.confidence}</p>
            <p><strong>Nota Importante:</strong> {prediction.note}</p>
          </div>
          <div className="prediction-stats">
            <h4>Distribuição das últimas 10 rodadas:</h4>
            <p>Banker: {prediction.recentDistribution.Banker.percentage}%</p>
            <p>Player: {prediction.recentDistribution.Player.percentage}%</p>
          </div>
        </div>
      </div>
      
      <div className="educational-section">
        <h2>📚 Conceitos de Machine Learning</h2>
        <div className="concepts">
          <div className="concept">
            <h3>1. Análise Estatística</h3>
            <p>Calculamos frequências de resultados históricos para entender distribuições.</p>
          </div>
          <div className="concept">
            <h3>2. Detecção de Padrões</h3>
            <p>Identificamos sequências e padrões nos dados históricos.</p>
          </div>
          <div className="concept">
            <h3>3. Distribuição de Probabilidade</h3>
            <p>Banker tem ~50.68% e Player ~49.32% de probabilidade - essas são as reais odds matemáticas.</p>
          </div>
          <div className="concept">
            <h3>4. Limite da Previsão</h3>
            <p>Em eventos aleatórios independentes, passado não prediz futuro. Isso é fundamental em probabilidade.</p>
          </div>
        </div>
      </div>
      
      <footer className="dashboard-footer">
        <p>⚠️ AVISO: Este aplicativo é apenas para fins educacionais.</p>
        <p>Não use para tomar decisões de apostas reais.</p>
        <p>Cada rodada é um evento independente com as mesmas probabilidades.</p>
      </footer>
    </div>
  );
};
