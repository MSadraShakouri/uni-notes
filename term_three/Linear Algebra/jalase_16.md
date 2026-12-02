# جلسه شانزدهم

۱۴۰۵/۰۹/۱۱

## ادامه فصل ؟

فرض کنید $\dim(V)=n$ و $\alpha$ یک مجموعه‌ی مولد و $\beta$ یک مجموعه‌ی مستقل خطی باشد. در این صورت:

برای مجموعه‌ی مولد $\alpha$:

$$
|\alpha| \geq n
$$

$$
|\alpha|=n \implies \alpha \text{ پایه است}
$$

$$
|\alpha|>n \implies \text{استراتژی حذف}
$$

استراتژی حذف: اعضایی را باید حذف کرد که ترکیب خطی بقیه‌اند.

برای مجموعه‌ی مستقل خطی $\beta$:

$$
|\beta| \leq n
$$

$$
|\beta|=n \implies \beta \text{ پایه است}
$$

$$
|\beta|<n \implies \text{استراتژی توسعه}
$$

استراتژی توسعه: اعضایی را باید اضافه کرد که ترکیب خطی بقیه نباشند.

---

**مثال:** مجموعه‌ی $\{(1,0,0),\ (1,1,0)\}$ را به پایه‌ای برای $\mathbb{R}^3$ گسترش دهید.

$$\text{استقلال}: \ \alpha\cdot(1,0,0)+\beta\cdot(1,1,0) = (0,0,0) \Longrightarrow (\alpha+\beta,\ \beta,\ 0) = (0,0,0) \Longrightarrow \alpha=\beta=0 \Longrightarrow \text{مستقل}$$

برای مولد کردن مجموعه و در نهایت پایه کردن آن، باید از استراتژی توسعه استفاده کرد و برداری اضافه کرد که ترکیب خطی بقیه نباشد.

$$\text{پایه‌ی استاندارد } \mathbb{R}^3: \ (1,0,0)\quad (0,1,0)\quad (0,0,1)$$

بردار $(1,0,0)$ جزو بردارهای خود سؤال است؛ دو بردار باقی‌مانده را تست می‌کنیم:

$$(0,1,0) = \alpha\cdot(1,0,0)+\beta\cdot(1,1,0) \Longrightarrow (\alpha+\beta,\ \beta,\ 0) = (0,1,0) \Longrightarrow \begin{cases} \beta = 1\\ \alpha = -1 \end{cases} \Longrightarrow \text{ترکیب خطی است و مناسب برای اضافه کردن نیست}$$

$$(0,0,1) = \alpha\cdot(1,0,0)+\beta\cdot(1,1,0) \Longrightarrow (\alpha+\beta,\ \beta,\ 0) = (0,0,1) \Longrightarrow \text{ترکیب خطی نیست، پس مناسب است}$$

$$\Longrightarrow \text{پایه}: \ S = \{(1,0,0),\ (1,1,0),\ (0,0,1)\}$$

---

**مثال:** مجموعه‌ی $\left\{ \begin{bmatrix} 1 & 0\\ 1 & 0 \end{bmatrix},\ \begin{bmatrix} 0 & 1\\ 0 & 1 \end{bmatrix} \right\}$ را به یک پایه برای ماتریس‌های $2\times2$ توسعه دهید.

بُعد پایه برای ماتریس‌های $2\times2$ برابر $4$ است؛ پس باید با استراتژی توسعه دو عضو به این مجموعه اضافه کنیم:

$$\text{پایه‌ی استاندارد ماتریس } 2\times2:\ \begin{bmatrix} 1 & 0\\ 0 & 0 \end{bmatrix}\quad \begin{bmatrix} 0 & 1\\ 0 & 0 \end{bmatrix}\quad \begin{bmatrix} 0 & 0\\ 1 & 0 \end{bmatrix}\quad \begin{bmatrix} 0 & 0\\ 0 & 1 \end{bmatrix}$$

$$\begin{bmatrix} 1 & 0\\ 0 & 0 \end{bmatrix} \overset{?}{=} \alpha\cdot\begin{bmatrix} 1 & 0\\ 1 & 0 \end{bmatrix}+\beta\cdot\begin{bmatrix} 0 & 1\\ 0 & 1 \end{bmatrix} = \begin{bmatrix} \alpha & \beta\\ \alpha & \beta \end{bmatrix} \Longrightarrow \text{ترکیب خطی نیست، پس مناسب است}$$

$$\begin{bmatrix} 0 & 1\\ 0 & 0 \end{bmatrix} \overset{?}{=} \alpha\cdot\begin{bmatrix} 1 & 0\\ 1 & 0 \end{bmatrix}+\beta\cdot\begin{bmatrix} 0 & 1\\ 0 & 1 \end{bmatrix}+\gamma\cdot\begin{bmatrix} 1 & 0\\ 0 & 0 \end{bmatrix} = \begin{bmatrix} \alpha+\gamma & \beta\\ \alpha & \beta \end{bmatrix} \Longrightarrow \text{ترکیب خطی نیست، پس مناسب است}$$

$$\Longrightarrow \text{پایه}:\ S = \left\{ \begin{bmatrix} 1 & 0\\ 1 & 0 \end{bmatrix},\ \begin{bmatrix} 0 & 1\\ 0 & 1 \end{bmatrix},\ \begin{bmatrix} 1 & 0\\ 0 & 0 \end{bmatrix},\ \begin{bmatrix} 0 & 1\\ 0 & 0 \end{bmatrix} \right\}$$

---

**قضیه:** فرض کنید $V$ یک فضای برداری باشد و $W$ زیرفضای $V$ باشد ($W\le V$)؛ در این صورت اگر بُعد فضای برداری $n$ باشد، داریم:

$$\dim(W)\le n$$

**اثبات:** فرض کنید $W$ دارای بُعد بیشتر از $n$، به طور مثال $n+1$ بردار مستقل باشد؛ چون $W\subseteq V$ است، پس $n+1$ عضو مستقل نیز عضو $V$ است و این امکان‌پذیر نیست؛ چون حداکثر اعضای مستقل خطی $V$ برابر بُعد آن یعنی $n$ است.

---

**قضیه:** اگر $W_1$ و $W_2$ دو زیرفضا از یک فضای برداری مثل $V$ باشند، در این صورت داریم:

$$\dim(W_1+W_2) = \dim(W_1)+\dim(W_2)-\dim(W_1\cap W_2) \qquad (\text{مثل اجتماع دو مجموعه})$$

---

**مثال:** فرض کنید $U$ و $W$ دو زیرفضای $\mathbb{R}^3$ به صورت زیر باشند؛ $\dim(U+W)$ را به دست آورید.

$$U = \{(x,y,z) \mid z=0\} = (x,y,0) = x\cdot(1,0,0)+y\cdot(0,1,0) \Longrightarrow \dim(U) = 2$$

$$W = \{(x,y,z) \mid x=0\} = (0,y,z) = y\cdot(0,1,0)+z\cdot(0,0,1) \Longrightarrow \dim(W) = 2$$

$$U\cap W = (0,y,0) = y\cdot(0,1,0) \Longrightarrow \dim(U\cap W) = 1$$

$$\Longrightarrow \dim(U+W) = \dim(U)+\dim(W)-\dim(U\cap W) = 2+2-1 = 3$$