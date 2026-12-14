---
title: "1.3 Реализация и оценка стратегических инициатив"
---

# Manage Strategic Initiatives (1.3)

<div class="process-card">
A structured approach to managing the organization's strategic initiatives, ensuring alignment with business strategy and effective execution.
</div>

## Process Definition

### Purpose
To establish a framework for managing strategic initiatives that drive organizational success.

### Scope
- Initiative management
- Resource allocation
- Progress tracking
- Performance measurement
- Risk management

### Inputs
- Business strategy
- Strategic goals
- Resource assessment
- Risk analysis
- Stakeholder input

### Outputs
- Initiative portfolio
- Implementation plans
- Progress reports
- Performance metrics
- Review schedule

## Process Flow

1. **Initiation**
   - Identify initiatives
   - Assess alignment
   - Evaluate feasibility
   - Allocate resources
   - Manage risks

2. **Planning**
   - Develop plans
   - Create timelines
   - Define metrics
   - Establish governance
   - Prepare documentation

3. **Execution**
   - Implement initiatives
   - Monitor progress
   - Manage resources
   - Mitigate risks
   - Communicate status

4. **Review**
   - Measure performance
   - Evaluate outcomes
   - Identify improvements
   - Update plans
   - Report results

## Key Activities

### 1.3.1 Initiative Identification
- Strategic alignment
- Feasibility assessment
- Resource evaluation
- Risk analysis
- Stakeholder engagement

### 1.3.2 Initiative Planning
- Plan development
- Timeline creation
- Metric definition
- Governance setup
- Documentation

### 1.3.3 Initiative Execution
- Implementation
- Progress tracking
- Resource management
- Risk mitigation
- Communication

## Performance Metrics

| Metric | Description | Target | Frequency |
|--------|-------------|--------|-----------|
| Initiative Alignment | % of initiatives aligned with strategy | >95% | Quarterly |
| Initiative Completion | % of initiatives completed | >80% | Quarterly |
| Resource Utilization | % of resources allocated to initiatives | >90% | Quarterly |
| Risk Mitigation | % of risks mitigated | >85% | Quarterly |
| Stakeholder Satisfaction | Satisfaction score | >80% | Annually |

## Tools and Resources

### Initiative Management
- Portfolio Management
- Resource Allocation
- Risk Assessment
- Progress Tracking
- Performance Metrics

### Planning
- Project Management
- Timeline Tools
- Metric Frameworks
- Governance Models
- Documentation Templates

### Execution
- Implementation Plans
- Progress Tracking
- Resource Management
- Risk Mitigation
- Communication Plans

## Best Practices

1. **Initiation**
   - Strategic alignment
   - Feasibility assessment
   - Resource evaluation
   - Risk analysis
   - Stakeholder engagement

2. **Planning**
   - Clear objectives
   - Realistic timelines
   - Measurable metrics
   - Effective governance
   - Comprehensive documentation

3. **Execution**
   - Effective implementation
   - Regular progress tracking
   - Efficient resource management
   - Proactive risk mitigation
   - Clear communication

## Common Challenges

### Initiation Challenges
- Strategic alignment
- Feasibility assessment
- Resource constraints
- Risk assessment
- Stakeholder engagement

### Planning Challenges
- Objective clarity
- Timeline realism
- Metric definition
- Governance setup
- Documentation

### Execution Challenges
- Implementation
- Progress tracking
- Resource management
- Risk mitigation
- Communication

## Risk Management

### Initiative Risks
1. Misalignment
2. Resource constraints
3. Implementation delays
4. Risk management
5. Measurement difficulties

### Mitigation Strategies
1. Regular reviews
2. Stakeholder engagement
3. Scenario planning
4. Progress tracking
5. Clear metrics

## Next Steps

1. Review [Business Strategy Development](../1.2_develop-business-strategy/index.md)
2. Explore [Strategic Goal Definition](../1.2_develop-business-strategy/1.2.2_define-and-evaluate-strategic-options-to-achieve-the-mission/index.md)
3. Learn about [Strategy Implementation](../1.2_develop-business-strategy/1.2.3_select-long-term-business-strategy/index.md)

## Подэлементы (7)

- [1.3.1 Разработка стратегических инициатив — Develop strategic initiatives](1.3.1_develop-strategic-initiatives/index.md)
- [1.3.2 Оценка стратегических инициатив — Evaluate strategic initiatives](1.3.2_evaluate-strategic-initiatives/index.md)
- [1.3.3 Выбор стратегических инициатив — Select strategic initiatives](1.3.3_select-strategic-initiatives/index.md)
- [1.3.4 Установление показателей верхнего уровня — Establish high-level measures](1.3.4_establish-high-level-measures/index.md)
- [1.3.5 Реализация стратегических инициатив — Execute strategic initiatives](1.3.5_execute-strategic-initiatives/index.md)
- [1.3.6 Контроль реализации стратегических инициатив — Review execution of strategic initiatives](1.3.6_review-execution-of-strategic-initiatives/index.md)
- [1.3.7 Корректировка стратегических инициатив и планов проектов по мере необходимости — Refine strategic initiatives and project plans as needed](1.3.7_refine-strategic-initiatives-and-project-plans-as-needed/index.md)

---

## Метрики APQC (15)

| Метрика | Категория | Ед. изм. | Формула |
|---|---|---|---|
| ACTIVE_AGENCIES Активные агентства-клиенты | initiative KR | шт |  |
| AGENCY_REVENUE Выручка от агентств-клиентов, KZT/год | initiative KR | KZT |  |
| ANALYST_HEADCOUNT Штат аналитиков, FTE | initiative KR | FTE |  |
| B2B_INTEL_REVENUE_SHARE Доля выручки ядра от B2B intelligence + мониторингов, % | initiative KR | % | B2B_INTEL_REVENUE_SHARE = SUM(bd_03_so_lines.total) по продуктам с bd_02_products.tags->>'line' = 'Elim Intelligence' ÷ выручка ядра (та же база заказов) × 100; окно — период (квартал), демо-записи [SIM] исключаются. Автосинк KPI-контура (тег auto-sync:orders). Предпосылка: продуктовые теги строк заказов (GAP G-176-a / IMS-181) — до тегирования метрика неисчислима (знаменатель и числитель совпадают, доля = 100 %). |
| DEAL_CYCLE_DAYS Средний цикл сделки, дней | initiative KR | дней |  |
| ESOMAR_MEMBER ESOMAR-членство (0/1) | initiative KR | flag |  |
| KEY_STAFF_TURNOVER Текучесть ключевых сотрудников, % | initiative KR | % |  |
| NEW_REQUESTS_Q Новых заявок/квартал (единый учёт) | initiative KR | шт/кв |  |
| QUALITY_STANDARD_PCT Проекты по стандарту качества (QA-чеклист), % | initiative KR | % |  |
| REPEAT_REVENUE_SHARE Повторяющаяся выручка (подписки/волны), % | initiative KR | % | REPEAT_REVENUE_SHARE = SUM(value) won-сделок клиентов, имеющих ≥1 предыдущую won-сделку ÷ SUM(value) всех won-сделок × 100 (bd_03_deals, org IMSI). Ключ клиента — company_id; при company_id IS NULL — нормализованное имя компании. Окно — период; демо-сделки [SIM] исключаются; legacy-сделки 2018–2022 учитываются только как признак предыдущей won-сделки. Автосинк (тег auto-sync:deals). Предпосылка: качество ключа company_id (GAP G-176-e / IMS-184). |
| REVENUE_PER_ANALYST Выручка ядра на аналитика, ₸/год | initiative KR | KZT |  |
| SNAPSHOT_CYCLE_TIME Срок Snapshot, раб. дней | initiative KR | дн. | SNAPSHOT_CYCLE_TIME — СЧИТАЕТСЯ ВНЕ KPI-СЛОЯ: реестра сроков оказания услуг (стадия 5.3.1) в sbos_v2 нет (GAP G-176-b / IMS-182). Правило ввода (ручное): старт — дата перехода заказа (SO) в статус confirmed, стоп — дата подписанного акта; единица — рабочие дни; окно — проект. Ввод — Ops/Delivery, тег manual:delivery. До появления реестра сроков значение не заполняется (ownership-guard). Целевое значение приведено к стандарту линейки — 10 рабочих дней (решение владельца 12.09.2026, гейт G-163-3 закрыт; комментарий 4bec4434-46f4-409a-91b3-0535edcc9612 на IMS-163). |
| SNAPSHOTS_SOLD Продано Snapshot/Deep Dive в год, шт | initiative KR | шт/год | SNAPSHOTS_SOLD = COUNT(bd_03_so_lines) по продуктам IMS-EI-001 (Deep Dive) и IMS-EI-003 (Market Snapshot) при bd_03_sales_orders.status='confirmed'; окно — год (по дате заказа). Строки только заказов org IMSI Elim; демо-записи [SIM] исключаются. Автосинк KPI-контура (тег auto-sync:orders). ДО РЕАЛИЗАЦИИ ПИСАТЕЛЯ (IMS-180) current_value не заполняется — ownership-guard: 0 вместо «нет данных» запрещён. Предпосылка: продуктовые теги строк заказов (GAP G-176-a / IMS-181). |
| TOP1_CONCENTRATION Концентрация топ-1 клиента в выручке ядра, % | initiative KR | % |  |
| WIN_RATE_CLOSED Win rate по закрытым сделкам, % | initiative KR | % |  |
