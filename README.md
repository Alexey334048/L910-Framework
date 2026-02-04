# Завод – минималистичный Node.js фреймворк

## Сущности
### Машины (machines)
- string: name
- number: power
- boolean: active
- Date string: installedAt
- Array: materials

### Рабочие (workers)
- string: name
- number: age
- boolean: onShift
- Date string: hiredAt
- Array: skills

## Роуты
GET /machines  
GET /machines/:id  
POST /machines  
PUT /machines/:id  
PATCH /machines/:id  
DELETE /machines/:id  

GET /workers  
GET /workers/:id  
POST /workers  
PUT /workers/:id  
PATCH /workers/:id  
DELETE /workers/:id  

## Запуск
npm install  
npm start  
