# BRO-S-SKIESHUB_TASK--4
#Build a REST  API with FLASK
# create a REST API that manages USER DATA .
#TOOLS PYTHON , FLASK CURL.
#  DELIVERABLE : FLASK APP WITH GET/POST/DELETE ROUTES.
#HINT/MINI GUIDE : USE FLASK TO CREATE ENDPOINT.
# STORE USER IN OR IN-MEMORY LIST.

from flask import Flask, request, jsonify

app = Flask(__name__)

# In-memory user list
users = []

# Root
@app.route('/')
def home():
    return "User API is running!"

# GET all users
@app.route('/users', methods=['GET'])
def get_users():
    return jsonify(users)

# GET user by ID
@app.route('/users/<int:user_id>', methods=['GET'])
def get_user(user_id):
    for user in users:
        if user['id'] == user_id:
            return jsonify(user)
    return jsonify({'message': 'User not found'}), 404

# POST (create user)
@app.route('/users', methods=['POST'])
def create_user():
    data = request.get_json()
    user = {
        'id': data['id'],
        'name': data['name'],
        'email': data['email']
    }
    users.append(user)
    return jsonify(user), 201

# PUT (update user)
@app.route('/users/<int:user_id>', methods=['PUT'])
def update_user(user_id):
    data = request.get_json()
    for user in users:
        if user['id'] == user_id:
            user['name'] = data.get('name', user['name'])
            user['email'] = data.get('email', user['email'])
            return jsonify(user)
    return jsonify({'message': 'User not found'}), 404

# DELETE user
@app.route('/users/<int:user_id>', methods=['DELETE'])
def delete_user(user_id):
    for user in users:
        if user['id'] == user_id:
            users.remove(user)
            return jsonify({'message': 'User deleted'})
    return jsonify({'message': 'User not found'}), 404

# Run the app
if __name__ == '__main__':
    app.run(debug=True)
