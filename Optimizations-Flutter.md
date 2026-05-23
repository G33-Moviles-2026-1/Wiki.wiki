# Cesar Avellaneda:

Profiling results page:
<img width="921" height="187" alt="image" src="https://github.com/user-attachments/assets/3bd994be-46f0-406d-857a-2912cb7c8ad2" />
<img width="921" height="114" alt="image" src="https://github.com/user-attachments/assets/ae88d556-d071-4862-a1c0-a0956ae68bd9" />

Optimizations proposed:

1. DateTime.now() × 2 per card per frame = objects allocated then immediately collected

<img width="843" height="197" alt="image" src="https://github.com/user-attachments/assets/1cde4e05-cf7f-40d1-a43a-81c362db7288" />


2. .where().toList()..sort() per card = intermediate list allocated then collected

<img width="475" height="534" alt="image" src="https://github.com/user-attachments/assets/04c8328f-9977-4879-9227-586cd4bc3863" />


3. Full favoritesControllerProvider watch = unnecessary rebuilds = more allocs

<img width="577" height="423" alt="image" src="https://github.com/user-attachments/assets/0c9e9553-b5c5-4a71-ac0c-427dc911b3fa" />

After Optimizations:

<img width="921" height="123" alt="image" src="https://github.com/user-attachments/assets/ff605b9a-0e02-475d-b11d-4033b2b13d98" />

<img width="921" height="150" alt="image" src="https://github.com/user-attachments/assets/f61aa88d-43ef-4a04-b7e9-4e78e9e64679" />

***

# [Daniel F. Ortiz](https://github.com/G33-Moviles-2026-1/Wiki/wiki/Micro%E2%80%90optimization-Strategy-%E2%80%90-Daniel)

