# Tiltfile

image_name = 'react-frontend'
image_tag = 'tilt-build'

custom_build(
    image_name,
    f'nerdctl build -t {image_name}:{image_tag} .',
    tag=image_tag,
    deps=['.'],
    disable_push=True,
    skips_local_docker=True
)

k8s_yaml(helm(
    release_name='react-frontend',
    chart='path/to/your/chart',  # <-- Replace with correct path
    values={
        'image.repository': image_name,
        'image.tag': image_tag
    }
))
