import requests
import random
import string

# GitHub API token'ınızı buraya girin
TOKEN = 'your_github_token'
USERNAME = 'your_github_username'

# GitHub API endpoint
url = "https://api.github.com/user/repos"

# Rastgele bir repo adı oluştur
def generate_random_repo_name():
    length = random.randint(5, 15)
    letters = string.ascii_lowercase
    return ''.join(random.choice(letters) for i in range(length))

# Repo oluşturma
def create_random_repo():
    repo_name = generate_random_repo_name()
    headers = {
        'Authorization': f'token {TOKEN}',
        'Accept': 'application/vnd.github.v3+json'
    }
    
    data = {
        'name': repo_name,
        'description': f'Rastgele oluşturulmuş repo: {repo_name}',
        'private': False,  # Eğer özel repo istiyorsanız True yapabilirsiniz
    }
    
    response = requests.post(url, headers=headers, json=data)
    
    if response.status_code == 201:
        print(f"Repo '{repo_name}' başarıyla oluşturuldu.")
    else:
        print(f"Repo oluşturulamadı: {response.status_code}, {response.text}")

# Repo oluştur
create_random_repo()
