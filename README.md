[script.js](https://github.com/user-attachments/files/27232574/script.js)
[style.css](https://github.com/user-attachments/files/27232573/style.css)
[index.html](https://github.com/user-attachments/files/27232151/index.html)<img width="1721" height="2212" alt="微信图片_20260429221548_23_1" src="https://github.com/user-attachments/assets/74357c63-e8c1-44e7-b13b-3dd2c4cd3f03" />
<img width="1740" height="2202" alt="微信图片_20260429221500_22_1" src="https://github.com/user-attachments/assets/668094c5-1ac3-4cc3-90c9-d8ed45705456" />
<img width="2042" height="1875" alt="微信图片_20260429224638_27_1" src="https://github.com/user-attachments/assets/af334fab-2e70-4fbc-a7af-e69ea1a6cad7" />
<img width="1733" height="2231" alt="微信图片_20260429221617_24_1" src="https://github.com/user-attachments/assets/e61d8e70-d1ec-4070-803b-ea7cb1ae157d" />
<img width="2518" height="1248" alt="微信图片_20260429225011_29_1" src="https://github.com/user-attachments/assets/0165685d-90cd-428e-a513-c34315ab8ee0" />
<img width="1721" height="2212" alt="微信图片_20260429221548_23_1" src="https://github.com/user-attachments/assets/6d56e5e1-1ea7-4e82-bf47-0317605926bd" />
<img width="2007" height="1849" alt="微信图片_20260429230803_35_1" src="https://github.com/user-attachments/assets/1621469b-b210-4d2a-a142-297756ca8b5b" />
<img width="2715" height="1381" alt="微信图片_20260429230631_34_1" src="https://github.com/user-attachments/assets/58d93e4f-8308-446d-8c2c-d6c83f02a915" />
<img width="2490" height="1518" alt="微信图片_20260429230430_33_1" src="https://github.com/user-attachments/assets/5b32f08a-84ef-4f8f-a393-42d9973d4de3" />
<img width="1732" height="2205" alt="微信图片_20260429230048_31_1" src="https://github.com/user-attachments/assets/27d081a3-29c8-412f-926d-2ebdcac2a445" />
<img width="2032" height="1872" alt="微信图片_20260429224932_28_1" src="https://github.com/user-attachments/assets/c2431173-5736-478e-a67b-5c16a84ba907" />
const themeBtn = document.getElementById("themeBtn");
const filters = document.querySelectorAll(".filter");
const cards = document.querySelectorAll(".card");

themeBtn.addEventListener("click", () => {
  document.body.classList.toggle("light");
});

filters.forEach((btn) => {
  btn.addEventListener("click", () => {
    filters.forEach((f) => f.classList.remove("active"));
    btn.classList.add("active");
    const type = btn.dataset.filter;
    cards.forEach((card) => {
      card.style.display =
        type === "all" || card.dataset.type === type ? "block" : "none";
    });
  });
});
