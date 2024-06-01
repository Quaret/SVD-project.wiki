## Вступление
Multiple Relatively Robust Representations ($MR^3$) - алгоритм, решающий Tridiagonal Symmetric Eigenvalue Problem ($TSEP$). Подробней о том, как именно он работает и вообще вся данная статья в деталях будет находиться в отдельном pdf-файле. Сейчас нам лишь важно рассмотреть, какие существуют способы использовать данный алгоритм для решения Bidiagonal Singular Value Decomposition ($BSVD$), и как мы их имплементировали. За основу взята [данная диссертация](https://d-nb.info/1002687853/34), 3-я глава.
## Black Box Approaches
Вообще, как вы могли заметить, сам $MR^3$ не решает $BSVD$; стало быть, нам необходимо каким-либо способом преобразовать исходную матрицу $A_{nxn}$ к бидиагональному виду, обозначим его $B_{nxn}$. 
\begin{equation}
\mathbf{B} = \text{diag}(a_1, \ldots, a_n) + \text{diag}_{+1}(b_1, \ldots, b_{n-1}).
\end{equation}

The goal is to compute the full \textit{singular value decomposition}

\begin{equation}
\mathbf{B} = \mathbf{U} \Sigma \mathbf{V}^*,
\end{equation}

where \(\mathbf{U}^* \mathbf{U} = \mathbf{V}^* \mathbf{V} = \mathbf{I}\) and \(\Sigma = \text{diag}(\sigma_1, \ldots, \sigma_n)\) with \(\sigma_1 \leq \cdots \leq \sigma_n\).

Далее встаёт вопрос: а как привести свести решение $BSVD$ К ($TSEP$), чтобы его обработал $MR^3$?
Существуют 2 простых способа, однако доказано (см. диссертацию), что они не годятся для BSVD. Как раз один из них мы и имплементируем, доказав его непригодность.
### Нормальные уравнения
$$\mathbf{BB}^* = \mathbf{U} \Sigma^2 \mathbf{U}^* \quad , \quad \mathbf{B}^* \mathbf{B} = \mathbf{V} \Sigma^2 \mathbf{V}^*$$

