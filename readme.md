create a new prject typescript and install the dependencies
install with npm install typescript @types/node --save-dev
create tsconfig.json file   
with npx tsc --init
create src folder and create index.ts file inside it
write some code in index.ts file
In `tsconfig.json`, uncomment the following lines:
- "outDir": "./dist"
- "rootDir": "./src"
install type/node with npm install -D @types/node
uncomment the following lines:
- "strict": true
- "noImplicitAny": true
- "strictNullChecks": true
- "alwaysStrict": true
- "noUnusedLocals": true
- "noUnusedParameters": true

const message: string = "Hello, TypeScript!";
console.log(message);   
compile the typescript code to javascript with npx tsc
run the compiled javascript code with node dist/index.js
![alt text](image.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)
![alt text](image-5.png)