```python
# Group LASSO优化算法实验

## 项目信息
课程: 优化算法与实现
主题: 1 - Group LASSO (凸优化+非光滑)
团队: 郭腾飞
提交日期: 2026.1.1

## 实验概述
本实验实现了Group LASSO（行稀疏多任务回归）问题的多种优化算法，包括：
1. ISTA(近端梯度下降) - 自定义实现
2. FISTA (加速近端梯度下降) - 自定义实现
3. ADMM (交替方向乘子法) - 自定义实现
4. CVXPY - 基准求解器（参考解）
5. PyTorch LBFGS - 基准求解器

## 环境要求
- Python 3.8+
- 依赖包详见 `requirements.txt`

# 安装依赖
pip install -r requirements.txt

# 运行试验
bash
jupyter notebook final_run.ipynb
```
