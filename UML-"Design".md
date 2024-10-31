Class Diagram for the Portfolio Project:

    +------------------+
    |      Asset       |
    +------------------+
    | - symbol: str    |
    | - historical_prices: pd.DataFrame |
    +------------------+
    | + fetch_current_price() -> float   |
    | + calculate_logarithmic_returns(start_date: datetime, end_date: datetime) -> pd.Series |
    +------------------+

    +------------------+
    |    Portfolio     |
    +------------------+
    | - assets: List[Asset]   |
    | - weights: List[float]  |
    | - sector: str           |
    | - transaction_history: List[Transaction] |
    | - balance_history: pd.DataFrame          |
    +------------------+
    | + net_worth(currency: str = 'USD') -> float |
    | + optimize_weights(model: OptimizationModel) -> None |
    | + calculate_return(start_date: datetime, end_date: datetime) -> float |
    | + calculate_risk(start_date: datetime, end_date: datetime) -> float |
    | + track_value_over_time() -> None |
    +------------------+

    +------------------+
    |   Transaction    |
    +------------------+
    | - asset_symbol: str     |
    | - date: datetime        |
    | - transaction_type: str (buy/sell) |
    | - quantity: float       |
    | - price: float          |
    +------------------+

    +------------------+
    | OptimizationModel (Abstract) |
    +------------------+
    | + optimize(assets: List[Asset], risk_tolerance: float) -> List[float] |
    +------------------+

    +------------------+
    |      MPTModel    |
    +------------------+
    | + optimize(assets: List[Asset], risk_tolerance: float) -> List[float] |
    +------------------+

    +------------------+
    |   RiskManager    |
    +------------------+
    | - risk_tolerance: float |
    +------------------+
    | + calculate_value_at_risk(portfolio: Portfolio, start_date: datetime, end_date: datetime) -> float |
    | + apply_risk_constraints(portfolio: Portfolio) -> None |
    +------------------+

    +------------------+
    | PortfolioEvaluator|
    +------------------+
    | + evaluate(portfolios: List[Portfolio], start_date: datetime, end_date: datetime) -> Dict |
    +------------------+

    +------------------+
    |   WebInterface   |
    +------------------+
    | - portfolios: List[Portfolio] |
    +------------------+
    | + render_dashboard(start_date: datetime = None, end_date: datetime = None) -> None |
    +------------------+
