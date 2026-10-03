# Evals and Testing

## Unit tests

URL parsing, validator, `build_days`, dedupe, `initData` check, Maps links.

## Extraction eval

- ~50 hand-labelled links.
- Targets: **precision ≥ 90%**, **recall ≥ 80%**.
- Compare caption-only vs video tier.

## Planner eval

Synthetic trips with traps (closed days, far-apart Must-gos, too many places).

- **100%** of final plans pass the validator.
- **≥ 90%** Must-go coverage when feasible.
- **< US$0.10** per plan.

## Real world

Our group plans one real trip. Success = everyone would use it again.

## Results

| Eval | Target | Result |
|---|---|---|
| Extraction precision (caption) | ≥ 90% | – |
| Extraction recall (caption) | ≥ 80% | – |
| Extraction recall (video) | ≥ 80% | – |
| Plans passing validator | 100% | – |
| Must-go coverage | ≥ 90% | – |
| Cost per plan | < $0.10 | – |
