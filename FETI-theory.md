# Theory behind PyFETI
## Solving with Dual Assembly
The PyFETI library is intended to provide easy function in order to solve, the dual assembly problem, namely:

```math
\begin{bmatrix}  \mathbf{K} & \mathbf{B}^{T} \\
                 \mathbf{B} & \mathbf{0}  
\end{bmatrix}
\begin{bmatrix} \mathbf{u} \\ 
\mathbf{\lambda} \end{bmatrix}
=
\begin{bmatrix} \mathbf{f} \\ 
\mathbf{0} \end{bmatrix}
```

Generally the block matrix $`\mathbf{K}`$ is singular due to local rigid body modes, then the inner problem is regularized by adding a subset of the inter-subdomain compatibility requirements:


```math
\begin{bmatrix} \mathbf{K} & \mathbf{B}^T\mathbf{G}^{T} & \mathbf{B}^{T} \\
                \mathbf{GB} & \mathbf{0} & \mathbf{0}   \\
                \mathbf{B} & \mathbf{0} & \mathbf{0}   \\
\end{bmatrix}
\begin{bmatrix} \mathbf{u} \\ 
\mathbf{\alpha} \\
\mathbf{\lambda} \end{bmatrix}
=
\begin{bmatrix} \mathbf{f} \\ 
\mathbf{0} \\
\mathbf{0} \end{bmatrix}
```

Where $`\mathbf{G}`$ is defined as $`-\mathbf{R}^T\mathbf{B}^T`$.

The Dual Assembly system of equation describe above can be broken in three equations.

```math
\mathbf{K}\mathbf{u} + \mathbf{B}^{T}\mathbf{\lambda}  + \mathbf{B}^{T} \mathbf{G}^T \mathbf{\alpha} = \mathbf{f} \\
\mathbf{G} \mathbf{B} \mathbf{\alpha} = 0 \\
\mathbf{B} \mathbf{u} = 0 
```

Then, the solution $`\mathbf{u}`$ can be calculate by:

```math
u =  \mathbf{K}^*( \mathbf{B}^{T} \mathbf{\lambda}  + \mathbf{f}) +  \mathbf{R} \mathbf{\alpha} \\
```

Where $`\mathbf{K}^*`$ is the generelize pseudoinverse and $`\mathbf{R}`$ is $`Null(\mathbf{K}) = \{r \in R: Kr=0\}`$, named the kernel of the $`\mathbf{K}`$ matrix.
In order to solve $`\mathbf{u}`$, the summation of all forces in the subdomain, interface, internal and external forces must be in the image of $`\mathbf{K}`$. This implies the $(B^{T}\lambda  + f)$ must be orthogonal to the null space of K.

```math
\mathbf{R} (\mathbf{B}^{T} \mathbf{\lambda}  + \mathbf{f} ) = \mathbf{0} \\
```

Physically, the equation above enforces the self-equilibrium for each sub-domain. Using the compatibility equation and the self-equilibrium equation, we can write the dual interface equilibrium equation as:


```math
\begin{bmatrix}  \mathbf{F} & \mathbf{G}^{T} \\
                 \mathbf{G} & 0  
\end{bmatrix}
\begin{bmatrix} \mathbf{\lambda}  \\ 
\mathbf{\alpha}
\end{bmatrix}
=
\begin{bmatrix} \mathbf{d} \\ 
\mathbf{e} \end{bmatrix}
```

Where $`\mathbf{F} = \mathbf{B} \mathbf{K}^* \mathbf{B}^T`$, $`\mathbf{G} = -\mathbf{R}^T \mathbf{B}^T`$, $`\mathbf{d} = \mathbf{B}\mathbf{K}^* \mathbf{f}`$ and $` \mathbf{e} =- \mathbf{R} ^T \mathbf{f} `$.
