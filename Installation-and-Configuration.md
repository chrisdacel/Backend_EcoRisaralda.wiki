# Prerequisites

- PHP 8.2+ 
- Composer
- MySQL 8.0
- Git
- React Vite


# Repository Cloning

| Step | Command / Action | Notes |
|------|------------------|-------|
| 1. Clone repository | ```git clone https://github.com/CrisMonsalve348/Conexion-EcoRisaralda.git && cd Conexion-EcoRisaralda``` | Replace `your-username` |
| 2. Install dependencies | ```composer install``` | Downloads required libraries |
| 3. Configure environment | ```cp .env.example .env && php artisan key:generate``` | Generates unique application key |
| 4. Edit `.env` | ```DB_CONNECTION=mysql<br>DB_HOST=127.0.0.1<br>DB_PORT=3306<br>DB_DATABASE=ecorisaralda<br>DB_USERNAME=root<br>DB_PASSWORD=``` | Adjust according to your database |
| 5. Create database and run migrations | ```php artisan migrate --seed``` | Seeder creates initial roles (`admin`, `tourist`, `operator`) |
| 6. Start server | ```php artisan serve``` | Access at: `http://localhost:5173` |