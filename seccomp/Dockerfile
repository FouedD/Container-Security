FROM nginx:alpine

# Copy the custom high-fidelity index page
COPY index.html /usr/share/nginx/html/index.html

# Configure Nginx to run on port 8080 instead of 80,
# and modify paths so they don't require root permissions to write to.
RUN sed -i 's/listen       80;/listen       8080;/g' /etc/nginx/conf.d/default.conf && \
    chown -R nginx:nginx /usr/share/nginx/html && \
    chown -R nginx:nginx /var/cache/nginx && \
    chown -R nginx:nginx /var/log/nginx && \
    chown -R nginx:nginx /etc/nginx/conf.d && \
    touch /var/run/nginx.pid && \
    chown -R nginx:nginx /var/run/nginx.pid

# Switch to the non-root Nginx user
USER nginx

# Expose the non-privileged port
EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]
