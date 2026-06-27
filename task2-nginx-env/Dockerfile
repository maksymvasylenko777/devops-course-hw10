FROM nginx:1.27-alpine

ARG CURRENT_ENVIRONMENT=local
ENV CURRENT_ENVIRONMENT=${CURRENT_ENVIRONMENT}

RUN printf '%s\n' \
  '<!doctype html>' \
  '<html lang="en">' \
  '<head>' \
  '  <meta charset="utf-8">' \
  '  <meta name="viewport" content="width=device-width, initial-scale=1">' \
  '  <title>HW10 Nginx ENV</title>' \
  '  <style>' \
  '    body { margin: 0; min-height: 100vh; display: grid; place-items: center; font-family: Arial, sans-serif; background: #f4f7fb; color: #142033; }' \
  '    main { width: min(720px, calc(100% - 48px)); padding: 40px; border: 1px solid #d6deeb; background: #ffffff; }' \
  '  </style>' \
  '</head>' \
  '<body>' \
  '  <main>' \
  '    <h1>HW10 Nginx ENV</h1>' \
  "    <p>Current environment: ${CURRENT_ENVIRONMENT}</p>" \
  '  </main>' \
  '</body>' \
  '</html>' \
  > /usr/share/nginx/html/index.html
